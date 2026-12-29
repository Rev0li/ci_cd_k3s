# Architecture et prérequis

## Objectif du chapitre

Comprendre les grandes étapes qui relient une modification de code à une
application déployée, puis identifier ce qu'il faut préparer avant
l'installation. Ce chapitre présente une architecture possible ; il ne
suppose pas qu'un outil soit déjà installé.

## Les notions essentielles

| Terme | Explication |
| --- | --- |
| **CI — intégration continue** | Automatisation des vérifications et de la construction de l'application lorsque son code évolue. |
| **CD — livraison ou déploiement continu** | Préparation et livraison des changements ; selon les règles retenues, leur déploiement peut être automatique ou soumis à validation. |
| **Image de conteneur** | Paquet contenant l'application et les éléments nécessaires à son exécution. |
| **Registre d'images** | Service qui conserve les images pour que les environnements puissent les récupérer. |
| **Kubernetes** | Plateforme qui organise et exécute des applications conteneurisées sur un ensemble de machines. |
| **K3s** | Distribution Kubernetes conçue pour être légère. |
| **GitOps** | Approche dans laquelle l'état souhaité des applications est décrit dans Git, puis rapproché de l'état réel du cluster. |
| **Secret** | Information sensible telle qu'un mot de passe, un jeton ou une clé, à protéger et à fournir uniquement aux composants autorisés. |

## Vue d'ensemble du parcours

```text
Code source dans Git
        |
        v
Jenkins : vérifie et construit l'application
        |
        v
Registre : conserve l'image produite
        |
        v
Dépôt GitOps : décrit la version et la configuration souhaitées
        |
        v
Argo CD : compare Git avec le cluster et applique les changements
        |
        v
K3s : exécute l'application et récupère son image depuis le registre
```

Cette vue est simplifiée. Le pipeline peut mettre à jour le dépôt GitOps ou
proposer une modification à faire valider. Selon les règles de l'environnement,
la synchronisation Argo CD peut être automatique ou manuelle.

## Rôle des composants

- **Dépôts Git :** conservent le code source et la configuration de déploiement.
  Ces contenus peuvent être séparés dans plusieurs dépôts pour distinguer leurs
  droits et leur cycle de validation.
- **Jenkins :** exécute les étapes de construction et de vérification décrites
  dans un pipeline.
- **Registre d'images :** stocke les images construites ; le cluster doit
  pouvoir les lire.
- **K3s :** fournit le cluster Kubernetes dans lequel les applications et
  certains outils sont exécutés.
- **Argo CD :** observe la configuration GitOps et aide à synchroniser le
  cluster avec l'état souhaité.
- **Vault :** centralise et protège des secrets ; les méthodes d'accès et
  d'injection dépendent des composants concernés.
- **Keycloak :** peut fournir une authentification centralisée aux outils qui
  l'acceptent ; les autorisations restent à définir dans chaque outil.
- **Helm et Kustomize :** aident à préparer les ressources Kubernetes. Leur
  usage dépend des applications et des choix de configuration.
- **cert-manager :** automatise la gestion des certificats Kubernetes à l'aide
  d'une autorité de certification configurée.
- **Prometheus :** collecte des métriques afin d'observer les composants et
  les applications configurés pour être supervisés.

## Préparer l'environnement

Avant de suivre les procédures à venir, inventorier :

1. **Les besoins :** application visée, environnements souhaités, utilisateurs,
   niveau de disponibilité et objectifs de sauvegarde et de restauration.
2. **Les machines :** système d'exploitation, capacité CPU, mémoire, stockage
   et accès d'administration pour les outils et le cluster. Les dimensions
   seront choisies selon la charge et les recommandations des composants.
3. **Le réseau :** résolution DNS, connectivité entre les composants, accès aux
   dépôts et au registre, accès sortants et éventuel proxy. Les ports et flux
   nécessaires seront définis pour chaque installation.
4. **Les accès :** comptes humains et techniques, droits minimaux, méthode
   d'authentification, gestion des secrets et certificats de confiance.
5. **Les versions :** versions compatibles des outils, méthodes d'installation
   et sources de téléchargement fiables à vérifier au moment de la mise en
   place.
6. **L'exploitation :** sauvegardes, emplacement des copies, restauration
   testée, supervision et procédures de mise à jour et de retour arrière.

## Dimensionner l'environnement

Les exigences minimales d'un outil ne suffisent pas à dimensionner une
plateforme : il faut partir des usages prévus. Pour un laboratoire, une
estimation prudente suffit ; pour une cible exploitée, collecter d'abord :

- le nombre d'utilisateurs, de requêtes par seconde (moyenne et pointe) et de
  transactions simultanées ;
- le nombre d'applications, d'environnements et de builds simultanés ;
- la taille initiale des bases de données et leur croissance ;
- le volume de logs par jour et la durée de conservation des logs et des
  métriques ;
- la disponibilité attendue, le **RTO** — durée d'interruption maximale
  tolérée — et le **RPO** — quantité maximale de données que l'on accepte de
  perdre, exprimée en durée.

| Composant | Ce qui consomme le plus | Point d'attention |
| --- | --- | --- |
| Contrôleur CI | CPU et mémoire pour l'interface et l'orchestration | Ne pas le confondre avec les environnements d'exécution des builds |
| Builds | CPU, mémoire et disque temporaires | Compilations et constructions d'images peuvent saturer une machine |
| Outil GitOps | Faible à modéré au début | Droits sur le cluster et disponibilité à définir |
| Applications | Requests et limits par pod | Dépend du trafic et du nombre de réplicas |
| Base de données | CPU, mémoire, stockage rapide | Sauvegardes et restauration à prévoir dès le départ |
| Métriques | Mémoire et disque | La rétention et le nombre de séries augmentent le stockage |
| Logs | Disque et débit | La rétention doit être choisie explicitement |

Les outils d'observabilité déployés dans le cluster consomment les ressources
des nœuds de travail : les inclure dans le calcul. Garder une marge pour la
croissance, la maintenance et les sauvegardes.

Avec l'équipe responsable de l'infrastructure, vérifier notamment le ratio de
**surallocation** CPU et mémoire des VM — une capacité affichée peut être
partagée avec d'autres machines —, les possibilités d'extension, les flux
réseau, le proxy, les certificats et les exigences de conformité.

## Sécurité et limites

Ne jamais placer de secrets réels dans le code, les exemples ou les dépôts
Git. Utiliser des paramètres à renseigner et les mécanismes de gestion des
secrets adaptés à l'environnement.

Les configurations simplifiées utiles à une démonstration — par exemple un
seul nœud de contrôle ou du stockage local — ne garantissent pas la haute
disponibilité ou la reprise après sinistre. Avant une utilisation en
production, vérifier les exigences de sécurité, de disponibilité, de
stockage et de restauration avec les responsables concernés.

## Points à retenir

- Jenkins construit et vérifie ; Argo CD rapproche l'état du cluster de la
  configuration GitOps.
- Le registre fournit les images ; Kubernetes exécute les applications.
- Les identités, les secrets, le réseau et les sauvegardes se préparent dès
  le début, pas seulement après le premier déploiement.

La suite du guide reviendra sur chaque étape du
[parcours de mise en place](parcours.md), avec des procédures et des
vérifications adaptées à un environnement choisi.
