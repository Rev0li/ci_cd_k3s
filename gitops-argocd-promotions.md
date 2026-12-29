# GitOps, Argo CD et promotion des versions

## Objectif

Comprendre comment GitOps permet de décrire un déploiement dans Git, comment
Argo CD rapproche cette description du cluster et comment une version peut
être promue entre plusieurs environnements.

Ce chapitre présente les principes et un exemple de circuit. Les procédures,
les configurations et les règles de validation seront détaillées dans les
parcours techniques.

## Qu'est-ce que GitOps ?

**GitOps** est une approche dans laquelle l'état souhaité d'un système est
décrit sous forme de fichiers versionnés dans Git. Un outil observe cette
source et aide à rapprocher l'état réel du système de l'état décrit.

Pour une application Kubernetes, la configuration Git peut notamment
indiquer l'image à utiliser, le nombre d'instances et les paramètres de
déploiement. L'historique Git permet de retrouver et de relire les
changements ; les protections et validations dépendent toutefois des règles
effectivement configurées sur le dépôt.

GitOps ne signifie pas que tout changement est automatiquement sûr ou
déployé : les droits, les contrôles, la synchronisation et les validations
doivent être choisis et vérifiés.

## Le rôle d'Argo CD

**Argo CD** est un outil de livraison continue pour Kubernetes. Il lit une
configuration depuis une source définie et compare l'état souhaité avec les
ressources présentes dans le cluster.

| Notion | Signification |
| --- | --- |
| **État souhaité** | Configuration que l'on souhaite appliquer, issue de la source configurée. |
| **État observé** | Ressources et état qu'Argo CD constate dans le cluster. |
| **Synchronisation** | Opération visant à appliquer l'état souhaité au cluster. Elle peut être manuelle ou automatique selon la configuration. |
| **Dérive** | Différence constatée entre l'état souhaité et l'état observé, par exemple après une modification directe dans le cluster. |

Une différence ne signifie pas toujours qu'un incident est en cours : un
changement peut simplement attendre sa synchronisation. De même, une
modification manuelle ne sera pas nécessairement corrigée immédiatement :
cela dépend des options et du mode de synchronisation configurés.

## Exemple de flux de livraison

```text
Code -> Jenkins : construction et contrôles
             |
             v
       Registre : publication de l'image
             |
             v
       Dépôt GitOps : modification de la référence d'image
             |
       Revue et fusion selon les règles
             |
             v
       Argo CD : comparaison et synchronisation
             |
             v
       Kubernetes : exécution de l'application
```

Jenkins peut proposer la modification GitOps ou être autorisé à l'effectuer,
selon la politique retenue. Argo CD applique ensuite la configuration selon
ses paramètres. La publication d'une image ne constitue pas, à elle seule,
un déploiement.

Le dépôt GitOps peut utiliser des manifests, **Kustomize** ou des charts
**Helm**, selon les besoins. Kustomize permet notamment d'adapter une base
de ressources à différents environnements ; Helm utilise des charts et des
valeurs configurables. Ces approches peuvent être choisies selon le contexte :
il n'est pas nécessaire de les utiliser toutes les deux.

## Promouvoir une version

Une **promotion** consiste à proposer une version déjà construite pour un
autre environnement, après les contrôles et validations requis. Les noms et
le nombre d'environnements varient selon les organisations.

Exemple de parcours :

1. Une version est construite, testée et publiée dans le registre.
2. Sa référence est déployée dans un environnement de développement.
3. La même version est proposée pour un environnement de test ou de recette.
4. Les personnes responsables vérifient le résultat et valident la version.
5. Si les conditions définies sont remplies, la version est proposée pour
   la production et déployée après les autorisations prévues.

Pour éviter de changer le contenu entre deux environnements, on peut
conserver les **digests** des images validées plutôt que reconstruire les
images ou se fier à un tag modifiable. Si une livraison comprend plusieurs
images, il faut identifier et promouvoir le bon ensemble. La configuration
propre à chaque environnement peut différer : les changements pertinents
doivent aussi être examinés et testés.

Voir [Dépôts Git et registre d'images](depots-git-et-registre.md) pour les
notions de tag et de digest.

## Contrôles et responsabilités

Avant de mettre en place une promotion, définir :

- qui peut proposer une version, l'approuver et la fusionner ;
- quels tests et contrôles sont obligatoires pour chaque environnement ;
- comment identifier la version exacte, les images associées et les
  changements de configuration ;
- comment conserver la preuve d'une validation, et quels changements exigent
  une nouvelle validation ;
- si et quand Argo CD synchronise automatiquement ou attend une action
  manuelle ;
- qui peut modifier le cluster directement et comment traiter une dérive.

Une proposition de modification, son approbation et sa fusion sont des
actions distinctes. De même, une synchronisation réussie ou une application
signalée comme saine par Argo CD ne remplace pas nécessairement une
validation fonctionnelle.

Les permissions de lecture et d'écriture du dépôt GitOps, ainsi que les
droits d'Argo CD sur le cluster, doivent être limités aux besoins de chaque
composant. Les secrets ne doivent pas être placés en clair dans Git.

## Déployer sans interruption et vérifier

Une synchronisation réussie signifie que les ressources ont été appliquées,
pas que l'application rend le service attendu. Plusieurs mécanismes aident à
limiter et détecter les problèmes :

- **Mise à jour progressive** (*rolling update*) : Kubernetes remplace les
  pods par étapes plutôt que tous en même temps. Avec au moins deux réplicas
  et des réglages adaptés, une partie des instances continue de répondre
  pendant la mise à jour.
- **Sondes de santé** : une sonde de *readiness* indique si un pod peut
  recevoir du trafic ; une sonde de *liveness* permet de redémarrer un
  conteneur bloqué. Des sondes absentes ou mal réglées peuvent envoyer du
  trafic vers une instance qui n'est pas prête, ou provoquer des redémarrages
  inutiles.
- **Tests après déploiement** : des tests rapides de bon fonctionnement
  (*smoke tests*), puis des tests d'intégration ou de bout en bout selon les
  besoins, vérifient le comportement réel dans l'environnement de test.
- **Observation** : les erreurs, la latence et la consommation de ressources
  sont comparées avant et après le changement.

Une version peut être considérée comme éligible à la production lorsque les
contrôles prévus — pipeline, analyse de qualité, sondes, tests et
observation — sont satisfaits, puis approuvée par les personnes responsables.
Ces étapes ne garantissent pas l'absence d'interruption : celle-ci dépend
aussi de l'application, de ses données et de ses dépendances.

## Retour arrière et limites

Un retour arrière peut consister à proposer dans Git une configuration
antérieure, puis à la faire synchroniser. La méthode exacte dépend des
politiques de validation et de l'état de l'application : une modification
directe dans le cluster peut être annulée par une synchronisation ultérieure.

Revenir à une image ou à des manifests antérieurs ne restaure pas
automatiquement les données. Les migrations de base de données, leur
compatibilité avec les versions précédentes et les sauvegardes doivent être
étudiées séparément. La présence des images nécessaires dans le registre doit
également être garantie pour la durée prévue.

## Vérifications avant la mise en place

- [ ] Le dépôt GitOps, sa structure et les sources de configuration sont définis.
- [ ] Les environnements, les responsables et les règles d'approbation sont identifiés.
- [ ] Les images et configurations d'une version peuvent être retrouvées.
- [ ] Les modes de synchronisation et les droits d'accès sont définis.
- [ ] Les contrôles et preuves de validation nécessaires à chaque promotion
      sont prévus.
- [ ] Le retour arrière, les migrations et la restauration des données sont
      pris en compte et seront testés.
- [ ] Les intégrations, y compris les refus d'accès attendus, seront vérifiées
      une fois les outils installés.

## À retenir

Git conserve la description souhaitée ; Argo CD aide à la rapprocher du
cluster. Une promotion maîtrisée nécessite aussi des droits, des contrôles et
une identification fiable de la version — pas seulement une synchronisation
technique réussie.
