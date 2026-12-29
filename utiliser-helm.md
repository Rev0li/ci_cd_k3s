# Utiliser Helm pour installer et mettre à jour des composants

## Objectif et périmètre

Cette procédure installe la CLI **Helm** sur un poste ou un serveur
d'administration, puis présente les opérations courantes : trouver et
examiner un chart, préparer ses valeurs, rendre les manifests, installer,
mettre à jour et revenir en arrière.

Les notions de chart, de valeurs et de release sont présentées dans
[Kubernetes, K3s et Helm](kubernetes-k3s-helm.md). Dans ce guide, les
composants de la plateforme sont ensuite déclarés dans Git et appliqués par
Argo CD : Helm sert alors surtout à **examiner et rendre** les charts, comme
dans [Installer Prometheus](installer-prometheus.md).

**Statut :** procédure relue et validée. Les commandes ont été vérifiées avec
Helm `4.3.1` ; elles n'ont pas été exécutées de bout en bout dans le cadre de
ce guide générique.

## 1. Choisir où installer Helm et quelle version

Installer Helm **uniquement là où il est utilisé** : sur le serveur du control
plane ou sur un poste d'administration disposant d'un accès au cluster. Les
nœuds de travail n'en ont pas besoin.

Choisir une version précise et vérifier sa compatibilité avec la version de
Kubernetes du cluster dans la
[matrice officielle](https://helm.sh/docs/topics/version_skew/). Chaque version
de Helm est testée avec un nombre limité de versions mineures de Kubernetes.

Helm 4 a modifié certaines options par rapport à Helm 3. Par exemple,
`--atomic` est remplacée par `--rollback-on-failure`. Utiliser la
documentation de la version installée.

K3s contient son propre contrôleur Helm, qui installe par exemple Traefik
grâce à des jobs `helm-install-*`. Ce contrôleur ne fournit pas la commande
`helm` dans le shell.

## 2. Installer la CLI sur Linux

Ouvrir un shell administrateur et vérifier les prérequis :

```bash
uname -m
command -v curl tar sha256sum install
command -v helm
```

Ce guide utilise l'archive `linux-amd64`, adaptée lorsque `uname -m` affiche
`x86_64`. Si `helm` est déjà présent, relever sa version et son origine avant
de le remplacer. Si un proxy est nécessaire, le définir pour cette session
seulement.

Télécharger l'archive et son empreinte dans un dossier temporaire. Remplacer
`vX.Y.Z` par la version retenue :

```bash
HELM_VERSION=vX.Y.Z
DOSSIER_HELM=$(mktemp -d)
cd "$DOSSIER_HELM"

curl --fail --show-error --location \
  -o "helm-${HELM_VERSION}-linux-amd64.tar.gz" \
  "https://get.helm.sh/helm-${HELM_VERSION}-linux-amd64.tar.gz"
curl --fail --show-error --location \
  -o "helm-${HELM_VERSION}-linux-amd64.tar.gz.sha256sum" \
  "https://get.helm.sh/helm-${HELM_VERSION}-linux-amd64.tar.gz.sha256sum"
```

Ne poursuivre que si les deux téléchargements réussissent. Ne jamais
contourner une erreur TLS avec `-k` : corriger plutôt la confiance dans
l'autorité de certification.

Vérifier l'empreinte, puis installer le binaire :

```bash
sha256sum -c "helm-${HELM_VERSION}-linux-amd64.tar.gz.sha256sum"
tar -xzf "helm-${HELM_VERSION}-linux-amd64.tar.gz" linux-amd64/helm
sudo install -o root -g root -m 0755 linux-amd64/helm /usr/local/bin/helm
helm version --short
```

`sha256sum -c` doit afficher `OK`. En cas d'échec, arrêter sans extraire ni
exécuter le binaire. Cette empreinte détecte une archive corrompue ou
modifiée ; téléchargée depuis la même source, elle ne remplace pas une
vérification de signature indépendante.

Supprimer ensuite le dossier temporaire :

```bash
cd ~
rm -r -- "$DOSSIER_HELM"
```

## 3. Donner l'accès au cluster

Helm utilise le même fichier **kubeconfig** que `kubectl`. Sur un serveur K3s,
le `kubectl` intégré trouve automatiquement son fichier, mais pas Helm : il
faut lui indiquer le chemin.

```bash
helm --kubeconfig /etc/rancher/k3s/k3s.yaml list --all-namespaces
```

Ou, pour la session courante seulement :

```bash
export KUBECONFIG=/etc/rancher/k3s/k3s.yaml
helm list --all-namespaces
```

Ce fichier donne des droits d'administrateur sur le cluster : ne pas le copier
sur les nœuds de travail, le partager ou le versionner. Sans kubeconfig,
Helm tente généralement de joindre `localhost:8080` et échoue.

La liste peut contenir des releases installées par K3s, comme Traefik. **Ne
pas les modifier avec la CLI** : le contrôleur K3s les réconcilie. Pour les
personnaliser, utiliser le mécanisme `HelmChartConfig` décrit dans la
documentation K3s.

## 4. Trouver et examiner un chart

Ajouter un dépôt de charts, puis lister les versions disponibles :

```bash
helm repo add <nom-depot> <url-du-depot>
helm repo update <nom-depot>
helm search repo <nom-depot>/<chart> --versions
```

Avant toute installation, examiner la version choisie :

```bash
helm show chart <nom-depot>/<chart> --version X.Y.Z
helm show values <nom-depot>/<chart> --version X.Y.Z > valeurs-par-defaut.yaml
helm show readme <nom-depot>/<chart> --version X.Y.Z
```

| À vérifier | Pourquoi |
| --- | --- |
| `version` et `appVersion` | La version du chart et celle de l'application installée sont distinctes. |
| `kubeVersion` | Plage de versions de Kubernetes déclarée par le chart. |
| Valeurs par défaut | Composants activés, ressources, stockage, exposition réseau. |
| Images référencées | Registres que les nœuds devront joindre. |
| Notes de mise à jour | Changements incompatibles entre versions. |

Utiliser uniquement des sources de charts connues et approuvées. Un chart peut
créer des droits étendus dans le cluster.

## 5. Préparer un fichier de valeurs

Ne recopier que les valeurs **modifiées**, pas tout le fichier par défaut :
le fichier reste lisible et les nouvelles valeurs par défaut des versions
suivantes s'appliquent.

```yaml
# valeurs-<composant>.yaml
exempleComposant:
  enabled: false
ressources:
  requests:
    cpu: 100m
    memory: 128Mi
```

Cet exemple est fictif : les clés dépendent de chaque chart. Ne placer **aucun
secret** dans ce fichier s'il est versionné ; utiliser le mécanisme de
secrets retenu pour la plateforme.

## 6. Rendre et contrôler avant d'appliquer

Ces commandes ne modifient pas le cluster. `helm lint` attend un chart local :
le récupérer d'abord avec `helm pull`.

```bash
helm pull <nom-depot>/<chart> --version X.Y.Z
helm lint <chart>-X.Y.Z.tgz --values valeurs.yaml
helm template <release> <chart>-X.Y.Z.tgz \
  --namespace <namespace> --values valeurs.yaml > rendu.yaml
```

Relire `rendu.yaml` : types de ressources créées, droits RBAC, exposition
réseau, volumes, images et ressources demandées. Les manifests rendus sont
ceux qu'Argo CD appliquerait.

Pour rendre sans accès au cluster, ajouter `--kube-version <version>` afin
de reproduire la version de Kubernetes ciblée.

## 7. Installer directement avec Helm

À utiliser **seulement si Helm est l'outil choisi pour gérer ce composant**.
Si le composant est déclaré dans Git et appliqué par Argo CD, ne pas
l'installer aussi avec Helm.

```bash
helm install <release> <nom-depot>/<chart> --version X.Y.Z \
  --namespace <namespace> --create-namespace \
  --values valeurs.yaml \
  --rollback-on-failure --wait --timeout 10m
```

- `--version` évite d'installer implicitement la dernière version.
- `--rollback-on-failure` désinstalle la release si l'installation échoue ;
  il active aussi l'attente de disponibilité.
- `--wait` attend que les ressources soient prêtes, dans la limite de
  `--timeout`.

Contrôler ensuite :

```bash
helm status <release> --namespace <namespace>
kubectl get pods --namespace <namespace>
```

## 8. Mettre à jour et revenir en arrière

Avant une mise à jour, relire les notes de version du chart, puis comparer
les rendus de l'ancienne et de la nouvelle version.

```bash
helm upgrade <release> <nom-depot>/<chart> --version X.Y.Z \
  --namespace <namespace> --values valeurs.yaml \
  --rollback-on-failure --timeout 10m
```

Fournir à chaque fois **le fichier de valeurs complet**. Sans aucune valeur
sur la ligne de commande, Helm reprend celles de la release précédente ; mais
dès qu'une option `--values` ou `--set` est passée, les anciennes valeurs ne
sont plus reprises. Passer explicitement le même fichier rend le résultat
prévisible. Éviter `--reuse-values`, qui fusionne d'anciennes valeurs de
manière peu visible.

Consulter l'historique et revenir à une révision :

```bash
helm history <release> --namespace <namespace>
helm get values <release> --namespace <namespace>
helm rollback <release> <revision> --namespace <namespace>
```

Un retour arrière Helm restaure les manifests d'une révision, **pas les
données** : migrations de base de données et volumes doivent être traités
séparément.

## 9. Désinstaller

```bash
helm uninstall <release> --namespace <namespace>
```

Avant de désinstaller, vérifier le devenir des données : selon la
StorageClass, supprimer un PVC peut supprimer définitivement le volume.
Les **CRDs** installées par un chart ne sont généralement pas supprimées par
`helm uninstall` : ne les supprimer qu'après avoir vérifié qu'aucun autre
composant ne les utilise, car leur suppression efface aussi les ressources
correspondantes.

## 10. Helm et Argo CD

Quand Argo CD gère un chart, il l'utilise pour **rendre** les manifests,
puis les applique lui-même. En conséquence :

- la release **n'apparaît pas** dans `helm list` ;
- `helm upgrade` et `helm rollback` ne s'appliquent pas : on modifie la
  version ou les valeurs dans Git, puis Argo CD synchronise ;
- les commandes `helm show`, `helm lint` et `helm template` restent utiles pour
  préparer et relire le changement avant de le proposer.

## Problèmes courants

| Symptôme | Piste |
| --- | --- |
| `helm: command not found` | Binaire absent de `/usr/local/bin` ou ce dossier absent du `PATH`. |
| Connexion à `localhost:8080` refusée | Kubeconfig non fourni : `--kubeconfig` ou `KUBECONFIG`. |
| Échec du téléchargement d'un chart | Proxy, DNS, confiance TLS ou URL du dépôt. |
| Erreur de compatibilité Kubernetes | `kubeVersion` du chart ou version de Helm incompatible avec le cluster. |
| Release bloquée en `pending-*` | Une opération précédente a été interrompue : consulter `helm history` avant toute nouvelle action. |
| Conflit lors de l'application | Les ressources sont déjà gérées par un autre outil, par exemple Argo CD ou K3s. |

## Contrôles avant de poursuivre

- [ ] La version de Helm est compatible avec le cluster et son empreinte a été
      vérifiée.
- [ ] Helm accède au cluster sans que le kubeconfig soit exposé.
- [ ] Les releases gérées par K3s ont été identifiées et ne sont pas modifiées.
- [ ] Pour chaque composant, l'outil qui le gère — Helm ou Argo CD — est choisi.
- [ ] Les valeurs sont versionnées sans secret et le rendu a été relu.

## Références officielles

- [Installation de Helm](https://helm.sh/docs/intro/install/)
- [Compatibilité avec Kubernetes](https://helm.sh/docs/topics/version_skew/)
- [Commandes Helm](https://helm.sh/docs/helm/helm/)
- [K3s : contrôleur Helm et HelmChartConfig](https://docs.k3s.io/helm)
- [Argo CD : utiliser Helm](https://argo-cd.readthedocs.io/en/stable/user-guide/helm/)
