# Gérer les composants de la plateforme en GitOps

## Objectif et périmètre

Ce chapitre décrit comment déclarer dans Git les composants **de la
plateforme** — Argo CD lui-même, la supervision, la gestion des secrets et des
certificats — pour qu'Argo CD les installe et les maintienne, comme il le fait
pour les applications.

Il explique aussi comment reprendre des composants déjà installés à la main
avec Helm, et comment reconstruire la plateforme après une panne.

Il suppose Argo CD installé et relié à Git : voir
[Installer Argo CD](installer-argocd.md). Les notions de Helm sont dans
[Utiliser Helm](utiliser-helm.md).

**Statut :** procédure à relire. Les syntaxes ont été vérifiées dans la
documentation d'Argo CD `v3.5.5` et les manifests d'exemple contre les schémas
de ses CRDs, mais ce modèle n'a pas été exécuté de bout en bout dans le cadre
de ce guide générique.

## 1. Pourquoi et à quel moment

Déclarer la plateforme dans Git apporte :

- des **mises à jour relues et tracées** : changer une version ou un réglage
  passe par une demande de fusion, avec la différence visible avant
  application ;
- un **retour arrière simple** : revenir au commit précédent ;
- la fin des **modifications oubliées**, faites à la main dans le cluster et
  perdues à la mise à jour suivante ;
- une **reconstruction rapide** : sur un cluster neuf, Argo CD redéploie tout
  ce qui est décrit.

**Le bon moment est juste après l'installation d'Argo CD**, avant les autres
composants. Seuls deux éléments restent forcément manuels : l'installation du
cluster et la première installation d'Argo CD. Tout composant installé
ensuite directement avec Helm devra être repris plus tard (voir la
[section 7](#7-reprendre-un-composant-déjà-installé-avec-helm)) : c'est
faisable, mais demande plus de précautions.

GitOps reconstruit la **configuration**, pas les **données** : métriques,
bases de données et secrets se protègent autrement (voir la
[section 10](#10-reconstruire-après-une-panne)).

## 2. Ce qui va dans Git, et ce qui n'y va pas

| Élément | Dans Git ? | Forme |
| --- | --- | --- |
| Charts des composants (Argo CD, supervision, injecteur Vault, opérateurs…) | Oui | Une Application par composant : chart, version et fichier de valeurs |
| Ressources hors chart (émetteurs de certificats, magasins de secrets, tableaux de bord…) | Oui | Manifests YAML |
| Projets Argo CD | Oui | Manifests `AppProject` |
| La CLI Helm | Non | C'est un outil d'administration, pas un composant déployé |
| Composants gérés par la distribution, par exemple Traefik dans K3s | Non, ou via le mécanisme de la distribution | Avec K3s : ressource `HelmChartConfig` |
| Mots de passe, jetons, clés privées | **Jamais en clair** | Gestionnaire de secrets ; seules leurs références sont versionnées |

## 3. Organiser les dépôts

Le standard est **un dépôt « plateforme »** avec un dossier par composant,
**séparé des dépôts applicatifs** : les responsables, les droits et le
rythme des changements diffèrent. Un dépôt par outil multiplie les accès à
gérer sans bénéfice.

```text
plateforme-gitops/
├── bootstrap/
│   └── racine.yaml                  # Application racine
├── projets/
│   └── plateforme.yaml              # AppProject de la plateforme
├── applications/                    # une Application par composant
│   ├── argocd.yaml
│   ├── kube-prometheus-stack.yaml
│   ├── external-secrets.yaml
│   ├── cert-manager.yaml
│   ├── vault-injector.yaml
│   └── ressources-plateforme.yaml   # applique le dossier manifests/
├── valeurs/                         # valeurs Helm, sans secret
│   ├── argocd/values.yaml
│   ├── kube-prometheus-stack/values.yaml
│   └── ...
└── manifests/                       # ressources hors chart
    ├── cert-manager-emetteurs/
    ├── external-secrets-magasins/
    └── grafana-tableaux-de-bord/
```

Protéger la branche suivie : modifications par demande de fusion uniquement,
relues par l'équipe plateforme. **Toute personne capable de modifier ce dépôt
peut agir en administrateur du cluster.**

## 4. Créer le projet de la plateforme

Les composants de la plateforme créent des ressources de niveau cluster
(CRDs, rôles, webhooks) : leur projet est donc plus permissif que celui d'une
application. Il reste limité aux **sources** et aux **namespaces** prévus.

```yaml
apiVersion: argoproj.io/v1alpha1
kind: AppProject
metadata:
  name: plateforme
  namespace: argocd
spec:
  description: Composants de la plateforme, gérés par l'équipe plateforme
  sourceRepos:
    - https://git.example.invalid/equipe/plateforme-gitops.git
    - https://argoproj.github.io/argo-helm
    - https://prometheus-community.github.io/helm-charts
    - https://charts.external-secrets.io
    - https://charts.jetstack.io
    - https://helm.releases.hashicorp.com
  destinations:
    - server: https://kubernetes.default.svc
      namespace: argocd
    - server: https://kubernetes.default.svc
      namespace: monitoring
    - server: https://kubernetes.default.svc
      namespace: external-secrets
    - server: https://kubernetes.default.svc
      namespace: cert-manager
    - server: https://kubernetes.default.svc
      namespace: vault
  clusterResourceWhitelist:
    - group: "*"
      kind: "*"
```

Un projet autorisé à déployer dans le namespace `argocd` dispose en pratique
de droits d'administrateur : le réserver à l'équipe plateforme. Les
applications métier utilisent leurs propres projets, plus restreints.

## 5. Déclarer un composant

Chaque Application combine **deux sources** : le chart, depuis son dépôt Helm,
et le fichier de valeurs, depuis le dépôt plateforme.

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: kube-prometheus-stack
  namespace: argocd
spec:
  project: plateforme
  sources:
    - repoURL: https://prometheus-community.github.io/helm-charts
      chart: kube-prometheus-stack
      targetRevision: X.Y.Z
      helm:
        releaseName: kube-prometheus-stack
        valueFiles:
          - $valeurs/valeurs/kube-prometheus-stack/values.yaml
    - repoURL: https://git.example.invalid/equipe/plateforme-gitops.git
      targetRevision: main
      ref: valeurs
  destination:
    server: https://kubernetes.default.svc
    namespace: monitoring
  syncPolicy:
    syncOptions:
      - CreateNamespace=true
      - ServerSideApply=true
```

- `ref: valeurs` donne un nom à la seconde source ; `$valeurs` désigne alors
  **la racine** de ce dépôt, et ne peut figurer qu'au début du chemin.
- La seconde source n'a pas de `path` : elle ne sert qu'à fournir des valeurs.
- `targetRevision` du chart est une **version exacte**, jamais `*` ni une
  plage.
- `releaseName` fixe le nom utilisé par le chart dans les noms et les labels
  des ressources. Il est indispensable pour reprendre une installation
  existante.
- `ServerSideApply=true` est nécessaire pour les charts dont les CRDs sont
  volumineuses, comme celui de la supervision.

Exemples de valeurs propres à certains composants :

| Composant | Réglage notable |
| --- | --- |
| Injecteur Vault, avec un Vault hors du cluster | `global.externalVaultAddr: https://vault.example.invalid:8200` ; ce réglage désactive le déploiement d'un serveur Vault et ne garde que l'injecteur |
| cert-manager | `crds.enabled: true` : les CRDs ne sont **pas** installées par défaut |
| External Secrets Operator | `installCRDs: true`, déjà actif par défaut |

Vérifier ces noms dans les valeurs de la version choisie : ils changent
parfois d'une version de chart à l'autre.

## 6. L'Application racine

Une Application dont la source est le dossier `applications/` crée toutes les
autres : c'est le modèle **« app of apps »**. On n'applique alors qu'un seul
fichier à la main.

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: plateforme
  namespace: argocd
spec:
  project: plateforme
  source:
    repoURL: https://git.example.invalid/equipe/plateforme-gitops.git
    targetRevision: main
    path: applications
  destination:
    server: https://kubernetes.default.svc
    namespace: argocd
```

Choix volontaires de cet exemple :

- **Pas de synchronisation automatique** au départ : chaque ajout de
  composant est examiné puis synchronisé manuellement. On pourra l'activer
  quand le modèle est maîtrisé.
- **Pas de finalizer** `resources-finalizer.argocd.argoproj.io`. Avec ce
  finalizer, supprimer l'Application racine, même par erreur, supprime en
  cascade les Applications enfants **et toutes leurs ressources** : toute la
  plateforme. Sans lui, les ressources restent en place.

### Ordre de déploiement

Certaines ressources dépendent d'autres : un émetteur cert-manager ne peut
pas être créé avant la CRD installée par cert-manager. Lors de la première
synchronisation, la validation échoue tant que la CRD n'existe pas.

Deux solutions :

- Sur l'Application qui applique `manifests/`, ajouter l'option
  `SkipDryRunOnMissingResource=true` et une politique de nouvelle tentative
  (`syncPolicy.retry`). Elle réussit dès que les CRDs sont présentes.
- Ou ordonner les Applications avec l'annotation
  `argocd.argoproj.io/sync-wave`. Depuis Argo CD 1.8, l'état de santé des
  Applications n'est plus évalué par défaut : il faut le réactiver dans
  `argocd-cm` (`resource.customizations.health.argoproj.io_Application`), sans
  quoi l'ordre n'attend pas qu'un composant soit prêt.

## 7. Reprendre un composant déjà installé avec Helm

Argo CD peut prendre en charge des ressources existantes : il les met à jour
au lieu de les recréer, et y ajoute son annotation de suivi
`argocd.argoproj.io/tracking-id`. Procéder **un composant à la fois** :

1. **Exporter les valeurs réellement appliquées :**

   ```bash
   helm get values <release> --namespace <namespace> --output yaml
   ```

   Les recopier dans `valeurs/<composant>/values.yaml`, en retirant tout
   secret.
2. **Relever les modifications faites hors Helm**, par exemple un type de
   Service changé ou un port exposé :

   ```bash
   kubectl get svc,ingress --namespace <namespace>
   ```

   Les reporter dans les valeurs, sinon Argo CD les annulera.
3. **Utiliser la même version de chart, le même nom de release et le même
   namespace** que l'installation existante.
4. **Créer l'Application sans synchronisation automatique**, puis examiner la
   différence dans l'interface : seules des annotations de suivi et des
   détails mineurs devraient apparaître. Toute suppression ou recréation
   annoncée doit être comprise avant de synchroniser.
5. **Synchroniser manuellement** et vérifier le composant.
6. **Ne plus utiliser `helm upgrade`** sur ce composant. Surtout, **ne pas
   lancer `helm uninstall`** pour faire le ménage : cela supprimerait les
   ressources désormais gérées par Argo CD. Les Secrets d'historique Helm
   `sh.helm.release.v1.*` peuvent être supprimés ensuite avec `kubectl`.

## 8. Argo CD se gère lui-même

Une fois le modèle maîtrisé, Argo CD peut gérer sa propre installation : son
Application pointe vers le chart `argo-cd` et `valeurs/argocd/values.yaml`.
La reprise suit la [section 7](#7-reprendre-un-composant-déjà-installé-avec-helm).

Précautions :

- garder cette Application en **synchronisation manuelle** ;
- un mauvais changement peut empêcher Argo CD de fonctionner, donc de se
  corriger : savoir réappliquer ses valeurs en dépannage avec
  `helm upgrade` et le fichier versionné, puis revenir à la gestion par
  Argo CD ;
- reprendre Argo CD **en dernier**, après les autres composants.

## 9. Secrets

Aucun secret n'est versionné en clair. Les composants récupèrent leurs
secrets depuis le gestionnaire de secrets, par exemple Vault, via External
Secrets Operator ou l'injecteur Vault ; Git ne contient que les **références**
à ces secrets.

Il reste quelques **secrets de démarrage**, nécessaires avant que ces
mécanismes fonctionnent, donc impossibles à récupérer de cette façon :

- l'identité qui permet à External Secrets Operator de s'authentifier auprès
  de Vault ;
- l'accès d'Argo CD au dépôt plateforme ;
- les certificats d'autorités internes nécessaires pour joindre Git ou Vault.

Les lister, conserver leurs valeurs dans un coffre **hors du cluster** et
écrire leur procédure de recréation : c'est le point faible d'une
reconstruction.

## 10. Reconstruire après une panne

Avec la plateforme dans Git, reconstruire un cluster devient :

1. Installer le cluster selon sa procédure.
2. Installer Argo CD avec Helm et `valeurs/argocd/values.yaml`.
3. Recréer les **secrets de démarrage**.
4. Appliquer le projet et l'Application racine :

   ```bash
   kubectl apply -f projets/plateforme.yaml
   kubectl apply -f bootstrap/racine.yaml
   ```

5. Synchroniser, puis vérifier chaque composant.

Ce que Git ne restaure **pas** :

| Élément | Protection |
| --- | --- |
| Historique des métriques | Souvent accepté comme perdu ; sinon stockage long terme externe |
| Tableaux de bord créés dans l'interface | Les décrire en code dans `manifests/` |
| Bases de données et volumes applicatifs | Sauvegardes externes et restauration testée |
| Contenu du gestionnaire de secrets | Sauvegardes propres à cet outil et clés de déverrouillage conservées hors de ses machines |
| Images de conteneurs | Sauvegarde du registre, ou capacité à reconstruire les images |
| Dépôts Git | Disponibilité du service Git, éventuellement un miroir |

Les sauvegardes de l'état Kubernetes, comme les snapshots etcd, restent
complémentaires : elles restaurent l'état exact du cluster d'origine, alors
que Git permet de reconstruire sur des machines neuves.

**Tester la reconstruction** sur un cluster de test, mesurer sa durée et
corriger la procédure : une reconstruction jamais testée ne doit pas être
considérée comme fiable.

## Problèmes courants

| Symptôme | Piste |
| --- | --- |
| `$valeurs/...` introuvable | Nom différent de celui déclaré dans `ref`, ou chemin non relatif à la racine du dépôt. |
| Synchronisation refusée par le projet | Dépôt Helm absent de `sourceRepos` ou namespace absent de `destinations`. |
| Échec : type de ressource inconnu | CRD pas encore installée : voir [l'ordre de déploiement](#ordre-de-déploiement). |
| L'ordre des vagues n'est pas respecté | État de santé des Applications non réactivé dans `argocd-cm`. |
| Reprise : Argo CD veut recréer des ressources | Nom de release, version du chart ou namespace différents de l'installation d'origine. |
| Un réglage disparaît après synchronisation | Il avait été fait hors Git : le reporter dans les valeurs. |
| CRDs refusées : annotation trop longue | Ajouter `ServerSideApply=true`. |

## Contrôles avant de poursuivre

- [ ] Le dépôt plateforme est séparé des dépôts applicatifs et sa branche est
      protégée.
- [ ] Le projet `plateforme` limite les sources et les namespaces.
- [ ] Chaque composant a une Application avec une version de chart exacte et
      un fichier de valeurs sans secret.
- [ ] Les composants repris ne sont plus modifiés avec Helm.
- [ ] Les secrets de démarrage sont listés, conservés hors du cluster et leur
      recréation est écrite.
- [ ] La reconstruction a été testée sur un cluster de test.

## Références officielles

- [Argo CD : sources multiples](https://argo-cd.readthedocs.io/en/stable/user-guide/multiple_sources/)
- [Argo CD : amorçage d'un cluster et app of apps](https://argo-cd.readthedocs.io/en/stable/operator-manual/cluster-bootstrapping/)
- [Argo CD : configuration déclarative](https://argo-cd.readthedocs.io/en/stable/operator-manual/declarative-setup/)
- [Argo CD : options de synchronisation](https://argo-cd.readthedocs.io/en/stable/user-guide/sync-options/)
- [Argo CD : vagues de synchronisation](https://argo-cd.readthedocs.io/en/stable/user-guide/sync-waves/)
- [Argo CD : état de santé des Applications](https://argo-cd.readthedocs.io/en/stable/operator-manual/health/)
- [Argo CD : suivi des ressources](https://argo-cd.readthedocs.io/en/stable/user-guide/resource_tracking/)
