# Intégration continue et Jenkins

## Objectif

Comprendre comment l'intégration continue aide une équipe à vérifier ses
modifications et à produire une version utilisable de son application. Ce
chapitre présente Jenkins et le fonctionnement général d'un pipeline, sans
imposer de langage ni de plateforme Git.

Les étapes d'installation, les commandes et les exemples de pipeline seront
traités dans les parcours techniques et la mise en application.

## Qu'est-ce que l'intégration continue ?

L'**intégration continue** ou **CI** consiste à intégrer régulièrement les
modifications de code et à exécuter des vérifications automatisées pour
détecter rapidement les problèmes. Un outil de CI lance ces vérifications,
conserve leur résultat et le rend visible à l'équipe.

Elle ne garantit pas à elle seule qu'une application soit sûre ou prête pour
la production : cela dépend notamment des tests réalisés, des contrôles
choisis et des revues humaines.

La **livraison continue** prépare une version qui peut être déployée après
les validations nécessaires. Le **déploiement continu** va plus loin : les
changements qui passent les contrôles sont déployés automatiquement. Ces
termes ne signifient donc pas tous la même chose.

## Quel est le rôle de Jenkins ?

Jenkins est un outil d'automatisation qui peut orchestrer les tâches de CI
et certaines étapes de livraison. Il suit une suite d'étapes appelée
**pipeline** : récupérer le code, exécuter les tests, construire une image
ou publier un résultat, par exemple.

Jenkins n'est pas le seul outil possible. Dans l'architecture GitOps présentée
par ce guide, il peut construire et publier une image puis proposer ou
effectuer une mise à jour dans Git ; **Argo CD** synchronise ensuite l'état
souhaité avec Kubernetes, selon la configuration et les validations retenues.
Publier une image ne déploie pas automatiquement l'application.

## Le parcours d'une modification

```text
Modification du code
        |
        v
Déclenchement du pipeline
        |
        v
Récupération du code -> construction et tests -> contrôles choisis
                                                    |
                              vérifications réussies |
                                                    v
                         Construction et publication de l'image
                                                    |
                                                    v
                         Proposition ou mise à jour du dépôt GitOps
                                                    |
                                                    v
                         Validation et synchronisation selon les règles
```

Cette chaîne est un exemple : les étapes dépendent de l'application et de
l'équipe. Les tests peuvent intervenir à différents moments et certains
contrôles sont facultatifs selon les besoins. Une publication ou une mise à
jour GitOps doit être conditionnée à la réussite des contrôles requis et aux
autorisations prévues.

## Les étapes courantes d'un pipeline

| Étape | À quoi sert-elle ? |
| --- | --- |
| Récupération du code | Obtenir la révision précise à construire et à vérifier. |
| Construction | Préparer l'application, par exemple en compilant son code ou en assemblant ses fichiers. |
| Tests et contrôles | Exécuter les tests et, selon les besoins, les analyses de qualité ou de sécurité. |
| Construction de l'image | Emballer l'application dans une image de conteneur. |
| Publication | Déposer l'image dans un registre lorsque les conditions définies sont remplies. |
| Mise à jour GitOps | Proposer ou modifier la référence d'image dans le dépôt de configuration selon les droits et validations prévus. |
| Résultat et nettoyage | Rendre le résultat et les journaux accessibles aux personnes autorisées, puis nettoyer les ressources temporaires selon les règles définies. |

Un échec doit être visible et empêcher les étapes qui dépendent de sa réussite.
Les rapports et journaux aident à diagnostiquer le problème, mais ne doivent
pas exposer de secrets.

## Comment le pipeline démarre-t-il ?

- **Déclenchement manuel :** une personne autorisée lance le pipeline ; utile
  notamment pour un essai ou une action contrôlée.
- **Webhook :** le service Git notifie Jenkins d'un événement. Cette solution
  nécessite que le service Git puisse joindre un point d'entrée Jenkins
  configuré et protégé.
- **Polling SCM :** Jenkins vérifie périodiquement si le dépôt a changé. Il
  n'exige pas de notification entrante, mais la détection dépend de la
  fréquence de vérification et génère des requêtes régulières.
- **Planification :** une tâche est lancée à intervalles définis, par exemple
  pour une vérification périodique.

Le choix dépend des possibilités de la plateforme Git, du réseau et des
besoins. Ces mécanismes peuvent être combinés ; ils ne sont pas
interchangeables dans tous les cas.

## Contrôleur, agents et Jenkinsfile

Le **contrôleur** organise les jobs, leur configuration et leur planification.
Un **agent** fournit un environnement dans lequel des étapes du pipeline sont
exécutées. Les agents peuvent être permanents ou créés temporairement, sur
des machines ou dans des environnements compatibles selon la configuration.

Un **Jenkinsfile** décrit un pipeline sous forme de code, généralement
versionné avec l'application. Il permet de revoir l'évolution du pipeline avec
le code, mais son exécution doit être encadrée : une modification du
Jenkinsfile peut changer les commandes lancées et les ressources utilisées.

Privilégier la séparation du contrôleur et des builds, et adapter l'isolation
des agents au niveau de confiance du code exécuté. En particulier, les
contributions non fiables ne doivent pas recevoir de secrets privilégiés ni
un accès non contrôlé aux ressources sensibles. L'accès à un démon Docker
peut donner des privilèges importants sur sa machine : il doit être évalué
avant de l'accorder.

## Accès et sécurité

- Utiliser des identités techniques distinctes et limitées pour lire le code,
  publier les images et, si nécessaire, modifier le dépôt GitOps.
- Fournir les secrets par un mécanisme adapté, sans les écrire dans le
  Jenkinsfile, les images ou les journaux. Le masquage des journaux ne remplace
  pas la restriction des accès.
- Protéger les modifications du pipeline, les branches sensibles et les
  opérations de publication ou de déploiement.
- Enregistrer la révision du code, les résultats des contrôles et la référence
  exacte de l'image produite pour faciliter la traçabilité et le retour arrière.
  Voir [Dépôts Git et registre d'images](depots-git-et-registre.md).
- Maintenir Jenkins, ses agents et ses extensions, et prévoir sauvegardes,
  supervision et restauration testée.

## Vérifications avant la mise en place

- [ ] Le code à construire et les tests ou contrôles indispensables sont identifiés.
- [ ] Les critères de publication et les validations humaines sont définis.
- [ ] Le mode de déclenchement et les flux réseau nécessaires sont choisis.
- [ ] Les environnements d'exécution des builds et leur niveau d'isolation sont prévus.
- [ ] Les accès aux dépôts, au registre et aux secrets sont limités et attribués.
- [ ] La traçabilité des versions et le traitement des échecs sont définis.
- [ ] Les sauvegardes, mises à jour et procédures de reprise sont prévues.

Les accès effectifs et les vérifications du pipeline seront testés une fois
les outils installés.

## À retenir

La CI rend les contrôles reproductibles et visibles. Jenkins les orchestre,
mais la qualité des résultats dépend des étapes retenues, des droits accordés
et de la manière de traiter les échecs. Dans le parcours GitOps de ce guide,
la construction par Jenkins et la synchronisation par Argo CD restent deux
responsabilités distinctes.
