# Installer Argo CD et configurer l'accès GitOps

## Objectif et périmètre

Cette procédure installe **Argo CD** dans un cluster K3s avec Helm, donne un
premier accès à son interface sans l'exposer sur le réseau, puis le relie à
un dépôt GitOps pour synchroniser une première application.

Les principes de GitOps et de promotion sont présentés dans
[GitOps, Argo CD et promotion des versions](gitops-argocd-promotions.md).
L'utilisation de Helm est détaillée dans
[Utiliser Helm](utiliser-helm.md).

L'authentification centralisée (SSO) n'est abordée qu'en principe : sa mise en
place dépend du fournisseur d'identité et sera traitée avec les identités et
les secrets.

**Statut :** procédure à relire. Elle s'appuie sur une installation réalisée
dans un POC ; les valeurs d'exemple ont été vérifiées par un rendu local du
chart `argo-cd` `10.10.5` (Argo CD `v3.5.5`), mais cette version générique
n'a pas été exécutée de bout en bout.

## 1. Prérequis

- Un cluster K3s fonctionnel et un accès administrateur avec `kubectl`.
- Helm installé et configuré pour accéder au cluster.
- Un dépôt GitOps contenant les manifests d'une application, par exemple
  une base et des overlays Kustomize.
- Un compte ou un jeton en **lecture seule** sur ce dépôt.
- L'accès des nœuds aux registres d'images utilisés par le chart, et l'accès
  d'Argo CD au serveur Git, directement ou via un proxy.

## 2. Comprendre ce qui est installé

| Composant | Rôle |
| --- | --- |
| `argocd-server` | API et interface web. |
| `argocd-repo-server` | Récupère les dépôts et produit les manifests (YAML, Kustomize, Helm). |
| `argocd-application-controller` | Compare l'état souhaité à l'état du cluster et applique les changements. |
| `argocd-applicationset-controller` | Génère des Applications à partir de modèles. |
| Redis | Cache utilisé par les autres composants. |

Argo CD reçoit des **droits étendus** sur le cluster pour pouvoir déployer.
Son interface et son API doivent donc être protégées comme un accès
administrateur.

Le chart installe aussi les CRDs `Application`, `AppProject` et
`ApplicationSet`.

## 3. Choisir la version

```bash
helm repo add argo https://argoproj.github.io/argo-helm
helm repo update argo
helm search repo argo/argo-cd --versions
```

Choisir une version du chart et noter la version d'Argo CD qu'elle installe
(`appVersion`). Vérifier que cette version d'Argo CD est testée avec la
version de Kubernetes du cluster, dans la page
[versions de Kubernetes testées](https://argo-cd.readthedocs.io/en/stable/operator-manual/tested-kubernetes-versions/).

```bash
helm show chart argo/argo-cd --version X.Y.Z
```

## 4. Préparer les valeurs

Exemple pour une installation de laboratoire, avec une seule instance par
composant :

```yaml
global:
  env:
    # Seulement si Argo CD doit passer par un proxy pour joindre Git.
    - name: HTTPS_PROXY
      value: "http://proxy.example.invalid:3128"
    - name: NO_PROXY
      value: "localhost,127.0.0.1,.svc,.cluster.local,10.42.0.0/16,10.43.0.0/16"

configs:
  params:
    server.insecure: false
  cm:
    url: https://argocd.example.invalid
  rbac:
    policy.default: role:readonly

dex:
  enabled: false
notifications:
  enabled: false
redis-ha:
  enabled: false

controller:
  replicas: 1
  resources:
    requests:
      cpu: 100m
      memory: 256Mi
    limits:
      memory: 1Gi

server:
  replicas: 1
  service:
    type: ClusterIP
  ingress:
    enabled: false
  resources:
    requests:
      cpu: 50m
      memory: 128Mi
    limits:
      memory: 512Mi

repoServer:
  replicas: 1
  resources:
    requests:
      cpu: 100m
      memory: 256Mi
    limits:
      memory: 1Gi

applicationSet:
  replicas: 1
  resources:
    requests:
      cpu: 50m
      memory: 128Mi
    limits:
      memory: 512Mi

redis:
  resources:
    requests:
      cpu: 50m
      memory: 64Mi
    limits:
      memory: 256Mi
```

| Réglage | Pourquoi |
| --- | --- |
| `global.env` | Le proxy des pods est distinct de celui de containerd, qui sert au téléchargement des images. `NO_PROXY` garde l'accès direct aux services du cluster ; ajouter les domaines internes nécessaires. Supprimer ce bloc sans proxy. |
| `server.insecure: false` | L'API reste servie en HTTPS. |
| `configs.cm.url` | Adresse publique prévue pour l'interface ; nécessaire au SSO. Remplacer l'exemple fictif. |
| `policy.default: role:readonly` | Un utilisateur connecté sans rôle explicite peut seulement consulter. |
| `dex`, `notifications` désactivés | Composants inutiles au démarrage ; à activer quand ils sont configurés. |
| `service.type: ClusterIP`, `ingress.enabled: false` | Aucune exposition réseau au démarrage. |
| `resources` | Valeurs de départ, à ajuster selon le nombre d'applications et la taille des dépôts. |

Ne placer **aucun mot de passe ni jeton** dans ce fichier. Il peut toutefois
contenir des adresses internes : le versionner dans un dépôt privé.

## 5. Rendre et relire

```bash
helm pull argo/argo-cd --version X.Y.Z
helm lint argo-cd-X.Y.Z.tgz --values valeurs-argocd.yaml
helm template argocd argo-cd-X.Y.Z.tgz --namespace argocd \
  --values valeurs-argocd.yaml > rendu-argocd.yaml
grep -E '^[[:space:]]*image:' rendu-argocd.yaml | sort -u
```

Dans le rendu, vérifier les composants présents, l'absence d'Ingress, le type
du Service `argocd-server` et les images. Les images peuvent provenir de
plusieurs registres : chacun doit être joignable depuis les nœuds.

Le rendu peut contenir des Secrets générés : ne pas le partager ni le
versionner, et le supprimer après relecture.

## 6. Installer

Vérifier qu'aucune installation n'existe déjà :

```bash
kubectl get namespace argocd
helm list --all-namespaces
```

Si le namespace ou une release Argo CD existe, examiner la situation avant
d'aller plus loin. Puis installer :

```bash
helm install argocd argo-cd-X.Y.Z.tgz \
  --namespace argocd --create-namespace \
  --values valeurs-argocd.yaml \
  --wait --timeout 10m
```

L'option `--rollback-on-failure` n'est volontairement pas utilisée : en cas
d'échec, les ressources restent présentes pour le diagnostic. Ne pas relancer
`helm install` après un échec : consulter `helm status` et corriger la cause,
puis utiliser `helm upgrade` avec les mêmes valeurs.

```bash
helm status argocd --namespace argocd
kubectl -n argocd get pods -o wide
kubectl -n argocd get events --sort-by=.metadata.creationTimestamp
```

Les cinq composants doivent être prêts.

Argo CD est installé ici par Helm. Il est possible, plus tard, de le faire
gérer par Argo CD lui-même depuis le dépôt GitOps. Dans ce cas, ne plus le
modifier avec `helm upgrade`.

## 7. Premier accès sans exposition réseau

Sur le serveur d'administration, ouvrir un port-forward limité à l'interface
locale et le laisser ouvert :

```bash
kubectl -n argocd port-forward --address 127.0.0.1 svc/argocd-server 8443:443
```

Ne pas utiliser `--address 0.0.0.0`, qui exposerait l'interface sur le réseau.

Depuis le poste d'administration, ouvrir un tunnel SSH vers ce port, en
vérifiant l'empreinte du serveur :

```bash
ssh -N -o ExitOnForwardFailure=yes \
  -L 127.0.0.1:8443:127.0.0.1:8443 utilisateur@serveur-admin.example.invalid
```

Ouvrir `https://localhost:8443`. Le certificat initial est autosigné : un
avertissement est attendu pour cet accès temporaire via le tunnel. Accepter
l'exception pour cette session uniquement ; ne pas désactiver la vérification
TLS de façon globale.

Récupérer le mot de passe initial du compte `admin` **dans une session
privée**, sans le copier dans un ticket ou une documentation :

```bash
kubectl -n argocd get secret argocd-initial-admin-secret \
  -o jsonpath='{.data.password}' | base64 -d; echo
```

1. Se connecter avec `admin`.
2. Changer le mot de passe dans **User Info → Update Password** et le
   conserver dans le gestionnaire de secrets prévu.
3. Se reconnecter avec le nouveau mot de passe.
4. Seulement ensuite, supprimer le Secret initial :

```bash
kubectl -n argocd delete secret argocd-initial-admin-secret
```

Ne jamais supprimer `argocd-secret` : il contient notamment l'empreinte du
mot de passe actif.

Fermer le tunnel et le port-forward après utilisation. Le compte `admin` sert
au démarrage et de secours ; les utilisateurs se connecteront ensuite par SSO.

## 8. Exposer durablement l'interface

Pour un usage partagé, préférer un **Ingress** avec un nom DNS et un
certificat approuvé, par exemple émis par cert-manager, plutôt qu'un
port-forward ou un port ouvert sur un nœud.

Déclarer cette exposition **dans les valeurs Helm** et mettre à jour
`configs.cm.url`. Une modification faite directement dans le cluster, par
exemple avec `kubectl patch` ou `kubectl edit`, n'est pas suivie : un
prochain `helm upgrade` peut l'annuler sans avertissement.

## 9. Connecter le dépôt GitOps en lecture seule

Argo CD ne doit pouvoir que **lire** le dépôt GitOps : les modifications
passent par des commits et des revues. Utiliser un compte technique ou un
jeton limité à la lecture de ce dépôt.

Les identifiants sont fournis dans un Secret Kubernetes portant un label
reconnu par Argo CD. Ce Secret ne doit pas être versionné en clair : le créer
depuis le gestionnaire de secrets, ou avec `kubectl` en lisant le jeton depuis
un fichier protégé pour éviter de l'écrire dans l'historique du shell :

```bash
kubectl -n argocd create secret generic depot-gitops \
  --from-literal=type=git \
  --from-literal=url=https://git.example.invalid/equipe/depot-gitops.git \
  --from-literal=username=compte-lecture \
  --from-file=password=/chemin/protege/jeton
kubectl -n argocd label secret depot-gitops \
  argocd.argoproj.io/secret-type=repository
```

Supprimer ensuite le fichier contenant le jeton selon la procédure locale.
Dans l'interface, **Settings → Repositories** doit afficher le dépôt avec
l'état `Successful`.

Si le serveur Git utilise une autorité de certification interne, l'ajouter à
la configuration TLS d'Argo CD plutôt que de désactiver la vérification.

## 10. Limiter les droits avec un projet

Un **AppProject** limite les dépôts sources et les destinations autorisés pour
les Applications qui lui appartiennent. Éviter le projet `default`, qui
autorise tout.

```yaml
apiVersion: argoproj.io/v1alpha1
kind: AppProject
metadata:
  name: mon-application
  namespace: argocd
spec:
  description: Applications de l'équipe, environnement dev
  sourceRepos:
    - https://git.example.invalid/equipe/depot-gitops.git
  destinations:
    - server: https://kubernetes.default.svc
      namespace: mon-application-dev
  clusterResourceWhitelist: []
```

`clusterResourceWhitelist: []` interdit les ressources de niveau cluster,
comme les namespaces ou les CRDs. Les créer séparément, par une personne
autorisée, ou les ajouter explicitement si le besoin est justifié.

## 11. Déclarer la première Application

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: mon-application-dev
  namespace: argocd
spec:
  project: mon-application
  source:
    repoURL: https://git.example.invalid/equipe/depot-gitops.git
    targetRevision: main
    path: overlays/dev
  destination:
    server: https://kubernetes.default.svc
    namespace: mon-application-dev
```

- `targetRevision` est la branche, le tag ou le commit suivi.
- `path` désigne le dossier à rendre ; un fichier `kustomization.yaml` y est
  détecté automatiquement.
- Aucune `syncPolicy` n'est déclarée : la synchronisation reste manuelle pour
  ce premier essai.

Versionner l'AppProject et l'Application dans le dépôt GitOps, puis les
appliquer une première fois :

```bash
kubectl apply -f appproject-mon-application.yaml
kubectl apply -f application-mon-application-dev.yaml
```

Dans l'interface, l'Application apparaît `OutOfSync`. Examiner la différence
proposée, puis lancer **Sync**. Contrôler ensuite :

```bash
kubectl -n argocd get applications
kubectl -n mon-application-dev get pods
```

L'Application doit être `Synced` et `Healthy`. Ces états indiquent que les
ressources sont appliquées et que Kubernetes les juge saines, **pas** que
l'application répond correctement : la vérifier fonctionnellement.

## 12. Activer la synchronisation automatique

Une fois le premier déploiement validé, un environnement de développement
peut être synchronisé automatiquement :

```yaml
spec:
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
```

| Option | Effet | Prudence |
| --- | --- | --- |
| `automated` | Applique automatiquement chaque nouveau commit suivi. | Réserver aux environnements où ce déploiement est accepté. |
| `prune: true` | Supprime du cluster les ressources retirées de Git. | Protéger les ressources portant des données, comme les PVC. |
| `selfHeal: true` | Annule les modifications faites directement dans le cluster. | Toute correction doit alors passer par Git. |

Pour les environnements de recette et de production, appliquer les règles de
promotion définies par l'équipe : revue et fusion humaines, éventuellement
synchronisation manuelle.

## 13. SSO et droits par groupe

Argo CD peut déléguer la connexion à un fournisseur OpenID Connect, puis
attribuer des rôles à partir des **groupes** présents dans le jeton :

```yaml
configs:
  rbac:
    policy.default: role:readonly
    scopes: '[groups]'
    policy.csv: |
      g, groupe-admins-argocd, role:admin
```

Le nom du groupe doit correspondre **exactement** à la valeur reçue : certains
fournisseurs envoient un chemin, par exemple `/groupe-admins-argocd`. La page
**User Info** de l'interface affiche les groupes réellement reçus.

Le secret client OIDC ne doit pas apparaître dans les valeurs : Argo CD peut
le lire dans `argocd-secret` grâce à une référence de la forme
`$nom.de.la.cle`, ce Secret étant alimenté par le gestionnaire de secrets.
Conserver un compte `admin` de secours fonctionnel avant d'activer le SSO.

## Étape suivante

Avant d'installer d'autres composants, organiser leur déclaration dans Git :
voir [Gérer les composants de la plateforme en GitOps](plateforme-gitops.md).
Les installer d'abord à la main avec Helm obligerait à les reprendre ensuite.

## Problèmes courants

| Symptôme | Piste |
| --- | --- |
| `ImagePullBackOff` | Accès des nœuds au registre de l'image exacte ; le proxy des pods ne corrige pas un téléchargement d'image. |
| Dépôt en échec dans **Repositories** | Proxy et `NO_PROXY` des pods, confiance TLS, droits du compte de lecture. |
| Application bloquée en `OutOfSync` après synchronisation | Ressource modifiée par un autre outil, ou champ réécrit par Kubernetes : examiner la différence. |
| Synchronisation refusée | Dépôt ou destination non autorisés par l'AppProject, ou ressource de niveau cluster interdite. |
| Rôle SSO non appliqué | Groupe absent du jeton, `scopes` incorrect, ou nom de groupe différent de celui reçu. |
| `helm upgrade` en conflit de champs | Des ressources ont été modifiées hors Helm : reporter la modification dans les valeurs ; `--server-side --force-conflicts` peut reprendre la propriété des champs. |
| Exposition perdue après une mise à jour | Elle avait été faite hors Helm : la déclarer dans les valeurs. |

## Contrôles avant de poursuivre

- [ ] La version d'Argo CD est testée avec la version du cluster.
- [ ] Les composants sont prêts et aucune exposition réseau non prévue n'existe.
- [ ] Le mot de passe `admin` a été changé et le Secret initial supprimé.
- [ ] Le dépôt GitOps est connecté en lecture seule, sans identifiant dans Git.
- [ ] Un AppProject limite les sources et destinations.
- [ ] Une première Application est `Synced`, `Healthy` et vérifiée
      fonctionnellement.
- [ ] Les choix de synchronisation automatique sont définis par environnement.

## Références officielles

- [Chart Helm argo-cd](https://github.com/argoproj/argo-helm/tree/main/charts/argo-cd)
- [Démarrage rapide](https://argo-cd.readthedocs.io/en/stable/getting_started/)
- [Configuration déclarative : dépôts, projets, applications](https://argo-cd.readthedocs.io/en/stable/operator-manual/declarative-setup/)
- [Projets](https://argo-cd.readthedocs.io/en/stable/user-guide/projects/)
- [Synchronisation automatique](https://argo-cd.readthedocs.io/en/stable/user-guide/auto_sync/)
- [RBAC](https://argo-cd.readthedocs.io/en/stable/operator-manual/rbac/)
- [Versions de Kubernetes testées](https://argo-cd.readthedocs.io/en/stable/operator-manual/tested-kubernetes-versions/)
