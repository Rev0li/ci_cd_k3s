# Installer Prometheus et vérifier la collecte

## Objectif et périmètre

Cette procédure installe **Prometheus** dans un cluster K3s avec le chart
Helm `kube-prometheus-stack`, géré par **Argo CD**. Elle vérifie ensuite la
collecte des métriques du cluster et explique comment ajouter celles d'une
application.

Elle suppose un cluster K3s fonctionnel — voir
[Installer et valider K3s sur SLES](installer-k3s-sles.md) — et une instance
Argo CD capable de lire le dépôt GitOps — voir
[Installer Argo CD](installer-argocd.md). Les notions sont présentées dans
[Observabilité : Prometheus et Grafana](observabilite-prometheus-grafana.md).

Grafana, Alertmanager et les alertes sont volontairement désactivés à ce
stade : ils feront l'objet d'une étape distincte, une fois la collecte
validée.

**Statut :** procédure relue et validée. Elle s'appuie sur une installation
réalisée dans un POC ; les valeurs d'exemple ci-dessous ont été vérifiées par
un rendu local du chart `92.18.0`, mais cette version générique n'a pas été
exécutée de bout en bout.

## 1. Prérequis

- Un accès administrateur au cluster avec `kubectl`, et Helm sur un poste
  autorisé, uniquement pour examiner et rendre le chart.
- Un accès en écriture au dépôt GitOps suivi par Argo CD, avec revue des
  modifications selon les règles de l'équipe.
- Un accès depuis Argo CD au dépôt du chart, et depuis les nœuds aux
  registres d'images référencés par le chart. Si un proxy ou un miroir interne
  est requis, le configurer sans désactiver la vérification TLS.
- Une StorageClass disponible et de l'espace sur le nœud qui portera le
  volume des métriques.

## 2. Choisir qui gère l'installation

Le chart peut être installé avec `helm install` ou déclaré dans Git et
appliqué par Argo CD. **Choisir une seule méthode** : une release installée à
la main n'est pas suivie par Argo CD, et deux outils qui modifient les mêmes
ressources se contredisent.

Ce guide retient la déclaration GitOps : Helm ne sert localement qu'à
examiner et rendre le chart, jamais à l'installer.

## 3. Vérifier la capacité et le stockage

```bash
kubectl get nodes -o wide
kubectl top nodes
kubectl get storageclass
```

Sur le nœud qui accueillera le volume, vérifier l'espace libre du répertoire
réellement utilisé par la StorageClass. Avec un stockage local comme
`local-path` :

- le volume est attaché à **un seul nœud** et le pod Prometheus y sera
  contraint ;
- sa politique de récupération est souvent `Delete` : supprimer le PVC peut
  supprimer les données ;
- il n'y a ni réplication ni haute disponibilité.

La consommation de Prometheus dépend surtout du nombre de séries collectées
et de la **rétention**. Fixer à la fois une durée et une taille maximale.

## 4. Choisir et examiner le chart

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update prometheus-community
helm search repo prometheus-community/kube-prometheus-stack --versions
```

Choisir une version précise et compatible avec la version de Kubernetes du
cluster, puis l'examiner :

```bash
helm show chart prometheus-community/kube-prometheus-stack --version X.Y.Z
helm show values prometheus-community/kube-prometheus-stack --version X.Y.Z
```

Remplacer `X.Y.Z` par la version retenue et la noter. Ne pas laisser Argo CD
suivre implicitement la dernière version.

Le chart installe notamment le **Prometheus Operator**, ses CRDs,
**node-exporter** (métriques des nœuds) et **kube-state-metrics** (état des
objets Kubernetes).

## 5. Préparer les valeurs

Exemple de valeurs pour un premier jalon dans K3s :

```yaml
grafana:
  enabled: false
alertmanager:
  enabled: false

# Composants du control plane intégrés au processus K3s : non exposés
# comme le chart l'attend par défaut.
kubeEtcd:
  enabled: false
kubeControllerManager:
  enabled: false
kubeScheduler:
  enabled: false
kubeProxy:
  enabled: false

defaultRules:
  rules:
    etcd: false
    kubeControllerManager: false
    kubeSchedulerAlerting: false
    kubeSchedulerRecording: false
    kubeProxy: false

prometheusOperator:
  resources:
    requests:
      cpu: 100m
      memory: 128Mi
    limits:
      cpu: 500m
      memory: 512Mi

prometheus:
  ingress:
    enabled: false
  prometheusSpec:
    retention: 7d
    retentionSize: 8GiB
    serviceMonitorSelectorNilUsesHelmValues: false
    podMonitorSelectorNilUsesHelmValues: false
    resources:
      requests:
        cpu: 500m
        memory: 1Gi
      limits:
        cpu: "2"
        memory: 4Gi
    storageSpec:
      volumeClaimTemplate:
        spec:
          storageClassName: local-path
          accessModes: ["ReadWriteOnce"]
          resources:
            requests:
              storage: 10Gi
```

Points à comprendre et à adapter :

| Réglage | Pourquoi |
| --- | --- |
| `retention` et `retentionSize` | Limitent la durée et la taille des données ; garder `retentionSize` sous la taille du volume pour laisser une marge. |
| `storageSpec` | Sans volume persistant, les métriques sont perdues quand le pod est recréé. |
| `resources` | Valeurs de départ pour un petit cluster ; les ajuster selon la consommation observée. |
| `kubeEtcd`, `kubeControllerManager`, `kubeScheduler`, `kubeProxy` | Dans K3s, ces composants s'exécutent dans le processus `k3s` et exposent par défaut leurs métriques localement : laissées actives, leurs cibles restent en échec. Les réactiver seulement après avoir configuré K3s pour exposer ces métriques et vérifié leur accès. |
| `defaultRules.rules.*` | Désactive les règles liées aux composants non collectés, qui produiraient sinon des alertes trompeuses. |
| `serviceMonitorSelectorNilUsesHelmValues: false` | Voir la [section 9](#9-ajouter-les-métriques-dune-application). |
| `prometheus.ingress.enabled: false` | L'interface n'est pas exposée ; l'accès se fait par port-forward. |

Ne placer aucun secret dans ces valeurs.

## 6. Rendre et relire les manifests

Avant toute publication, rendre localement le chart avec les mêmes valeurs,
enregistrées dans un fichier temporaire `values.yaml` qui ne sera pas
versionné :

```bash
helm pull prometheus-community/kube-prometheus-stack --version X.Y.Z
helm lint kube-prometheus-stack-X.Y.Z.tgz --values values.yaml \
  --kube-version <version-kubernetes>
helm template kube-prometheus-stack kube-prometheus-stack-X.Y.Z.tgz \
  --namespace monitoring --kube-version <version-kubernetes> \
  --values values.yaml > rendered.yaml
```

Dans `rendered.yaml`, vérifier au minimum :

- l'absence d'objets Grafana, Alertmanager et Ingress ;
- la ressource `Prometheus` avec la rétention, le volume et les ressources
  attendus ;
- les ServiceMonitors créés : API server, kubelet, CoreDNS, node-exporter,
  kube-state-metrics, l'Operator et Prometheus lui-même ;
- l'absence des cibles et règles volontairement désactivées.

Supprimer ensuite les fichiers temporaires.

## 7. Déclarer l'Application Argo CD

Exemple de manifeste à placer dans le dépôt GitOps, à l'emplacement utilisé
pour les autres Applications. Les valeurs y sont intégrées pour rester lisibles
dans ce guide ; avec l'organisation décrite dans
[Gérer la plateforme en GitOps](plateforme-gitops.md#5-déclarer-un-composant),
elles sont placées dans un fichier de valeurs séparé :

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: kube-prometheus-stack
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://prometheus-community.github.io/helm-charts
    chart: kube-prometheus-stack
    targetRevision: X.Y.Z
    helm:
      valuesObject:
        # Recopier ici les valeurs de la section 5.
        grafana:
          enabled: false
  destination:
    server: https://kubernetes.default.svc
    namespace: monitoring
  syncPolicy:
    syncOptions:
      - CreateNamespace=true
      - ServerSideApply=true
```

- `targetRevision` reprend la version exacte retenue.
- `project: default` est un exemple : utiliser de préférence un projet
  Argo CD limité aux destinations et sources autorisées.
- `ServerSideApply=true` est nécessaire, car certaines CRDs du chart
  dépassent la taille maximale de l'annotation utilisée par l'application
  côté client. Ne pas contourner cette limite avec `Replace=true`.
- Aucune synchronisation automatique n'est déclarée : la première
  synchronisation reste manuelle et contrôlée.

Faire relire et fusionner la modification. Si les Applications ne sont pas
découvertes automatiquement, par exemple par une ApplicationSet, appliquer
le manifeste une fois depuis le dépôt à jour :

```bash
kubectl apply -f <chemin>/kube-prometheus-stack.yaml
```

## 8. Synchroniser et vérifier

Lancer la synchronisation depuis l'interface Argo CD ou avec sa CLI :

```bash
argocd app sync kube-prometheus-stack
argocd app wait kube-prometheus-stack --sync --health
```

Puis contrôler les ressources :

```bash
kubectl get pods,pvc,services -n monitoring -o wide
kubectl get events -n monitoring --sort-by=.lastTimestamp
```

L'installation est terminée lorsque l'Application est `Synced` et
`Healthy`, que le pod Prometheus est prêt et que le PVC est `Bound`.

Pour interroger Prometheus, relever le nom du Service, puis ouvrir un
port-forward temporaire depuis un poste autorisé :

```bash
kubectl get services -n monitoring
kubectl -n monitoring port-forward service/<service-prometheus> 9090:9090
```

Ouvrir `http://localhost:9090` et exécuter ces requêtes :

| Requête | Résultat attendu |
| --- | --- |
| `up` | Une ligne par cible, avec la valeur `1` |
| `count(up == 0)` | Aucun résultat ou `0` : aucune cible en échec |
| `node_memory_MemAvailable_bytes` | Une série par nœud |
| `kube_pod_info` | Les pods du cluster |

Chaque cible en échec doit être expliquée et corrigée. Fermer le
port-forward après les contrôles. `metrics-server`, utilisé par
`kubectl top`, reste utile pour les valeurs instantanées mais ne conserve
pas d'historique.

## 9. Ajouter les métriques d'une application

Prometheus ne collecte une application que si elle **expose ses métriques
au format Prometheus** et si une ressource indique où les lire.

### L'application expose-t-elle le bon format ?

Tester l'endpoint depuis le cluster avant toute configuration. La réponse
doit être du texte au format d'exposition Prometheus, par exemple :

```text
# HELP http_server_requests_seconds ...
# TYPE http_server_requests_seconds histogram
http_server_requests_seconds_count{method="GET",status="200",uri="/api"} 42
```

Une réponse JSON n'est pas collectable. Avec Spring Boot, par exemple,
l'endpoint Actuator `/actuator/metrics` renvoie du JSON ; il faut ajouter la
dépendance `micrometer-registry-prometheus` et exposer l'endpoint
`prometheus` pour obtenir `/actuator/prometheus`. Exposer ces endpoints de
gestion sur un **port séparé**, non publié par l'Ingress, limite les accès.

### Déclarer la cible avec un ServiceMonitor

Le Service de l'application doit nommer le port de métriques. Exemple de
ServiceMonitor, à placer avec les manifests de l'application :

```yaml
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: mon-application
  namespace: mon-namespace
spec:
  selector:
    matchLabels:
      app.kubernetes.io/name: mon-application
  endpoints:
    - port: management
      path: /actuator/prometheus
      interval: 30s
```

`selector` doit correspondre aux labels du **Service**, et `port` au **nom**
du port déclaré dans ce Service.

Par défaut, le chart configure Prometheus pour ne retenir que les
ServiceMonitors portant le label `release: <nom-de-la-release>`. Deux
solutions :

- conserver ce comportement et ajouter ce label à chaque ServiceMonitor ;
- ou, comme dans l'exemple de la section 5, définir
  `serviceMonitorSelectorNilUsesHelmValues: false` : Prometheus retient alors
  les ServiceMonitors de tous les namespaces. Limiter ensuite qui peut en
  créer.

Après synchronisation, la cible doit apparaître dans **Status → Targets**
avec l'état `UP`, et `up{job="..."}` doit valoir `1`.

## 10. Problèmes courants

| Symptôme | Piste |
| --- | --- |
| CRDs rejetées : annotation trop longue | Synchroniser avec `ServerSideApply=true`. |
| L'Operator démarre mais ne crée pas Prometheus | Il a pu démarrer avant les CRDs : vérifier ses journaux, puis redémarrer son pod une fois les CRDs établies. |
| PVC `Pending` | StorageClass, mode `WaitForFirstConsumer`, espace et règles de placement. |
| Pod `Pending` | Requests trop élevées pour les nœuds, selectors ou taints. |
| `ImagePullBackOff` | Accès des nœuds aux registres, proxy, miroir interne. |
| Cibles etcd, scheduler ou controller-manager en échec | Composants non exposés par K3s : les désactiver ou configurer leur exposition. |
| Cible applicative absente | Label `release` manquant, `selector` ou nom de port incorrect. |
| Cible applicative `DOWN` | Endpoint absent, au mauvais format, ou flux réseau bloqué. |

## 11. Retour arrière et limites

- Pour revenir en arrière, restaurer la version précédente dans le dépôt
  GitOps et laisser Argo CD réconcilier.
- Avant de supprimer l'Application ou le PVC, décider du devenir des
  données : avec une politique `Delete`, elles sont perdues.
- Un seul Prometheus avec un volume local n'est pas hautement disponible.
- Sans Alertmanager ni règles adaptées, aucune notification n'est envoyée :
  les alertes font l'objet de l'étape suivante.

## Contrôles avant de poursuivre

- [ ] La version du chart est épinglée et compatible avec le cluster.
- [ ] Le rendu local a été relu et ne crée ni Ingress, ni composant non prévu.
- [ ] L'Application Argo CD est `Synced` et `Healthy`.
- [ ] Le pod Prometheus est prêt et son PVC est `Bound` sur le nœud prévu.
- [ ] Toutes les cibles attendues sont `UP`, ou leurs échecs sont expliqués.
- [ ] La rétention et la consommation de stockage sont suivies.

## Références officielles

- [Chart kube-prometheus-stack](https://github.com/prometheus-community/helm-charts/tree/main/charts/kube-prometheus-stack)
- [Prometheus Operator : ServiceMonitor](https://prometheus-operator.dev/docs/developer/getting-started/)
- [Argo CD : options de synchronisation](https://argo-cd.readthedocs.io/en/stable/user-guide/sync-options/)
- [Prometheus : format d'exposition](https://prometheus.io/docs/instrumenting/exposition_formats/)
- [Spring Boot : métriques Prometheus](https://docs.spring.io/spring-boot/reference/actuator/metrics.html)
