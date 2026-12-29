# Observabilité : Prometheus et Grafana

## Objectif

Comprendre comment observer une plateforme et ses applications, et découvrir
le rôle de Prometheus et de Grafana. Ce chapitre présente les principes
généraux ; l'installation, les requêtes et la configuration détaillée seront
traitées dans les parcours techniques.

## Pourquoi observer une plateforme ?

Une application peut être déployée et pourtant répondre lentement ou produire
des erreurs. L'**observabilité** consiste à utiliser les informations émises
par les systèmes pour comprendre leur fonctionnement et enquêter sur leurs
problèmes.

La **supervision** utilise notamment ces informations pour suivre l'état des
services, détecter des situations anormales et prévenir les personnes
responsables. Les deux approches sont complémentaires.

Les principales informations utilisées sont :

| Information | À quoi sert-elle ? | Exemple |
| --- | --- | --- |
| **Métriques** | Mesures numériques observées dans le temps. | Nombre de requêtes ou utilisation de mémoire. |
| **Logs** ou journaux | Enregistrements d'événements produits par un composant. | Message d'erreur lors d'une connexion. |
| **Traces** | Informations permettant de suivre le parcours d'une requête entre des composants instrumentés. | Étapes d'une requête passant par une API et une base de données. |

Une métrique peut montrer qu'un problème existe, tandis que des logs ou des
traces peuvent aider à en rechercher la cause. Leur disponibilité dépend de
l'instrumentation et des outils configurés : installer Prometheus et Grafana
ne collecte pas automatiquement tous les logs et toutes les traces.

## Le rôle de Prometheus

**Prometheus** est un système de collecte et de stockage de métriques sous
forme de séries temporelles. Dans un usage courant, il interroge
périodiquement des points d'accès de métriques configurés : on parle de
**collecte** ou de *scrape*.

Les points d'accès interrogés sont appelés **cibles**. Certaines applications
exposent leurs propres métriques ; pour d'autres composants, un programme
appelé **exporter** peut exposer des métriques dans un format que Prometheus
sait collecter.

Prometheus permet aussi d'interroger les données et d'évaluer des règles
d'alerte. La collecte d'une cible et le stockage des données nécessitent une
configuration adaptée : la présence d'une application dans Kubernetes ne
garantit pas que ses métriques sont disponibles ou collectées.

## Le rôle de Grafana

**Grafana** est un outil de visualisation qui peut interroger différentes
sources de données, dont Prometheus. Il permet de construire des **tableaux
de bord** composés de graphiques et d'indicateurs.

Un tableau de bord Grafana ne crée pas les métriques : leur collecte et la
connexion à une source doivent fonctionner. Grafana propose également des
fonctions d'alerte, selon la configuration retenue.

## Comment les composants travaillent ensemble

```text
Applications, nœuds et composants Kubernetes
                    |
                    | exposent des métriques directement
                    | ou par l'intermédiaire d'exporters
                    v
             Prometheus les collecte
                    |
                    | données et requêtes
                    v
          Grafana affiche les tableaux de bord

Règles d'alerte -> évaluation -> notification aux personnes responsables
```

Le parcours d'une alerte dépend du système choisi : par exemple, une règle
peut être évaluée par Prometheus avec **Alertmanager** pour gérer les
notifications, ou par les fonctions d'alerte de Grafana. Dans les deux cas,
les règles, les destinataires et les canaux doivent être configurés et testés.

## Que faut-il surveiller ?

Commencer par les besoins et les conséquences pour les utilisateurs plutôt
que de multiplier les graphiques.

- **Application :** disponibilité, erreurs et temps de réponse ; compléter
  selon les fonctions importantes.
- **Cluster et nœuds :** capacité et utilisation des ressources, état des
  nœuds et des composants nécessaires au fonctionnement.
- **Stockage et base de données :** espace disponible, fonctionnement et
  résultats des sauvegardes et restaurations.
- **Chaîne de déploiement :** échecs de pipeline, disponibilité des composants
  et difficultés de synchronisation.

Ces exemples ne sont pas collectés automatiquement dans tous les cas. Pour
chaque signal, définir sa source, son responsable et la façon de le vérifier.

### Moyenne ou percentile ?

Une latence moyenne peut masquer les requêtes les plus lentes. Le **p95**
— 95e percentile — est la durée sous laquelle se terminent 95 % des requêtes
observées : il reflète l'expérience des 5 % de requêtes les plus lentes. Une
hausse du p95 peut révéler une saturation, une contention ou un démarrage
lent, même lorsque la moyenne reste stable. Le calcul dépend de la façon dont
l'application ou l'outil mesure les durées et de la fenêtre de temps choisie.

Les taux d'erreurs, par exemple les réponses HTTP `5xx`, et la latence p95
sont souvent utilisés comme signaux pour décider d'un retour arrière après
un déploiement.

### Logs et traces : Loki, Alloy et Tempo

Prometheus ne collecte que des métriques. D'autres outils peuvent compléter
l'observabilité :

- **Loki** stocke et permet d'interroger les logs ; un agent tel que
  **Grafana Alloy**, généralement déployé sur chaque nœud, les collecte et les
  envoie.
- **Tempo** stocke les traces distribuées. Les applications doivent être
  instrumentées pour les émettre, souvent avec OpenTelemetry.

Grafana peut afficher métriques, logs et traces côte à côte. Ces outils
consomment du stockage et des ressources selon les volumes et la rétention :
les ajouter seulement lorsque le besoin et la capacité sont confirmés.

## Concevoir des alertes utiles

Une alerte doit signaler une situation qui demande une action identifiable.
Pour chacune, préciser :

1. **Le signal et la condition :** ce qui est mesuré et quand une situation
   devient préoccupante.
2. **La durée :** combien de temps la condition doit persister avant de
   déclencher l'alerte, si cela est pertinent.
3. **La responsabilité :** qui reçoit la notification et par quel canal.
4. **La réaction :** quelle première vérification effectuer et où trouver
   la procédure associée.

Tester la réception et la résolution de l'alerte, puis ajuster les seuils
selon les observations. Trop d'alertes ou des seuils inadaptés peuvent
masquer les situations réellement importantes.

## Stockage, sécurité et limites

- Prévoir la capacité de stockage et la **rétention**, c'est-à-dire la durée
  pendant laquelle les métriques sont conservées.
- Limiter les accès aux interfaces et aux points de collecte, protéger les
  échanges et gérer les identités selon les besoins.
- Ne pas inclure de secrets ou de données personnelles inutiles dans les
  métriques, labels, logs, tableaux de bord ou notifications.
- Prévoir la supervision du système de supervision lui-même : une absence
  de données peut aussi révéler un problème de collecte.
- Tester la sauvegarde et la reprise des configurations et, si nécessaire,
  des données selon les objectifs de conservation.

Les métriques instantanées affichées par certains outils d'administration ne
remplacent pas nécessairement un historique de métriques. Inversement, des
graphiques ne prouvent pas à eux seuls qu'une application répond correctement
aux besoins des utilisateurs.

## Vérifications avant la mise en place

- [ ] Les services critiques, les personnes responsables et les besoins
      d'observation sont identifiés.
- [ ] Les métriques nécessaires, leurs sources et leur disponibilité sont
      définies.
- [ ] Les accès réseau, les droits et la protection des échanges sont prévus.
- [ ] La capacité de stockage et la durée de conservation sont choisies.
- [ ] Les tableaux de bord, les alertes et leurs destinataires sont prévus.
- [ ] Les tests de collecte, de notification et de reprise sont planifiés.

## À retenir

Prometheus collecte et permet d'interroger des métriques ; Grafana peut les
visualiser et contribuer aux alertes. Leur utilité dépend des données
disponibles, des responsabilités définies et de la vérification régulière
des tableaux de bord et des alertes.
