# Kubernetes, K3s et Helm

## Objectif

Comprendre comment Kubernetes organise l'exécution d'applications
conteneurisées, ce qu'apporte K3s et comment Helm aide à installer des
composants. Ce chapitre présente les concepts essentiels : les procédures
d'installation et les exemples pratiques viendront dans les parcours
techniques.

## Pourquoi utiliser Kubernetes ?

Une application peut être distribuée sous forme d'une ou plusieurs images
de conteneur. Lorsque plusieurs instances ou plusieurs machines sont
nécessaires, il faut organiser leur exécution, leur réseau et leur stockage.

**Kubernetes** est une plateforme d'orchestration qui aide à gérer ces
applications. On lui décrit l'**état souhaité** : par exemple, le nombre
d'instances d'une application. Ses contrôleurs cherchent ensuite à
rapprocher l'état observé de cet état souhaité, dans les limites des
ressources et des configurations disponibles.

Kubernetes ne rend pas automatiquement une application hautement disponible
ou sécurisée. Ces propriétés dépendent notamment du nombre de machines, du
stockage, du réseau, des droits et de la conception de l'application.

## De quoi se compose un cluster ?

Un **cluster** Kubernetes est un ensemble de machines, appelées **nœuds**,
qui participent au fonctionnement de la plateforme.

| Élément | Rôle général |
| --- | --- |
| **Control plane** | Reçoit les demandes adressées à l'API Kubernetes, conserve l'état du cluster et coordonne les décisions de placement et de gestion. |
| **Nœud de travail** ou **worker** | Exécute généralement les applications et les composants nécessaires à leur fonctionnement. |
| **API Kubernetes** | Point d'entrée utilisé par les outils et les utilisateurs autorisés pour consulter ou modifier les ressources du cluster. |

Selon l'installation, un nœud du control plane peut aussi exécuter des
applications. La répartition et le nombre de nœuds sont des choix
d'architecture, pas une garantie automatique de disponibilité.

```text
Outil ou utilisateur autorisé
             |
             v
       API Kubernetes
             |
       Control plane
         /       \
        v         v
     Worker     Worker
       |           |
      Pods        Pods
```

Le schéma est simplifié : les composants internes, le réseau et le stockage
ne sont pas représentés.

## Les ressources à connaître

Une **ressource Kubernetes** décrit un objet ou un état à gérer dans le
cluster. Elle est souvent définie dans un fichier appelé **manifest**,
généralement au format YAML.

| Ressource ou notion | Utilité |
| --- | --- |
| **Namespace** | Organise les ressources dans un espace logique et permet d'appliquer certaines règles par périmètre. Ce n'est pas à lui seul une frontière de sécurité complète. |
| **Pod** | Plus petite unité déployable dans Kubernetes ; il contient un ou plusieurs conteneurs qui partagent notamment une partie de leur environnement réseau. |
| **Deployment** | Décrit la gestion d'instances d'une application, par exemple leur nombre et leurs mises à jour. |
| **Service** | Fournit un point d'accès stable à un ensemble de pods correspondant à des critères définis. |
| **Ingress** | Décrit des règles d'accès HTTP ou HTTPS vers des services ; il nécessite un contrôleur compatible pour les appliquer. |
| **PersistentVolumeClaim (PVC)** | Demande de stockage persistant pour une application, satisfaite par un volume adapté lorsqu'il est disponible. |
| **ConfigMap / Secret** | Ressources utilisées pour fournir de la configuration ou des informations sensibles aux applications. |

Les ressources sont complémentaires : par exemple, un Deployment peut gérer
les pods d'une application, tandis qu'un Service permet de les joindre.
Un Ingress peut ensuite exposer ce Service si un contrôleur est installé et
correctement configuré.

Les Secrets Kubernetes nécessitent une protection adaptée : contrôle des
droits, chiffrement au repos et gestion de leur distribution. Voir aussi
[Identités et secrets](identites-et-secrets.md).

## Stockage et sauvegardes

Un conteneur ou un pod peut être recréé : les données qu'il stocke uniquement
dans son système de fichiers éphémère ne doivent pas être considérées comme
durables. Un volume persistant permet de conserver des données indépendamment
du cycle de vie d'un pod, selon les garanties de la solution de stockage.

Un PVC n'est **pas une sauvegarde** et ne garantit pas à lui seul la haute
disponibilité. Un volume local à une machine peut devenir inaccessible si
celle-ci est perdue. Prévoir des sauvegardes adaptées aux données et tester
leur restauration.

La sauvegarde de l'état du cluster et celle des données applicatives sont
deux sujets distincts : restaurer l'état de Kubernetes ne restaure pas
nécessairement le contenu des volumes ou des bases de données.

## Qu'est-ce que K3s ?

**K3s** est une distribution Kubernetes conçue pour être légère. Elle
regroupe plusieurs composants nécessaires au fonctionnement d'un cluster et
propose des choix par défaut pour simplifier la mise en place.

K3s peut convenir à une démonstration ou à d'autres usages selon les besoins,
mais le choix d'une distribution et de sa configuration dépend notamment de
la disponibilité attendue, du stockage, des sauvegardes, du support et des
contraintes de l'organisation.

### Modules noyau et conteneurs

Le noyau Linux peut charger des modules pour ajouter des fonctions. `modprobe`
charge un module pour la session en cours ; une configuration du système peut
demander son chargement au démarrage, après un redémarrage.

Deux exemples aident à comprendre les prérequis d'un nœud Kubernetes :

- **`overlay`** fournit OverlayFS, qui peut présenter les couches d'une image
  de conteneur comme un système de fichiers unifié, avec une couche distincte
  pour les changements du conteneur. Le moteur de conteneurs peut ainsi
  exploiter le stockage en couches des images.
- **`br_netfilter`** permet au trafic traversant les bridges Linux d'être
  traité par les hooks Netfilter, utilisés par les règles réseau Linux.

Leur présence et leur chargement requis dépendent du noyau, de la distribution
et du plugin réseau. Charger `br_netfilter` ne crée pas de règles de pare-feu
et ne garantit pas, à lui seul, l'application des NetworkPolicies : cela
dépend aussi du plugin réseau et de sa configuration. Vérifier les prérequis
de la distribution et de la configuration Kubernetes retenues.

## Qu'apporte Helm ?

**Helm** aide à préparer et gérer des applications Kubernetes à partir de
paquets appelés **charts**.

| Terme | Explication |
| --- | --- |
| **Chart** | Ensemble de fichiers décrivant un paquet Kubernetes, souvent avec des modèles de ressources configurables. |
| **Valeurs** | Paramètres fournis au chart pour adapter son rendu à un environnement. |
| **Release** | Installation d'un chart gérée par Helm, avec sa configuration et son historique. |

Un chart et ses valeurs permettent de produire des ressources Kubernetes
adaptées à un environnement. Il faut néanmoins examiner le chart, ses
versions, ses valeurs et les ressources générées avant installation ou mise
à jour. Les versions et leur compatibilité doivent être vérifiées.

Helm peut être utilisé directement ou dans un flux GitOps selon les outils et
la configuration retenus. Pour éviter des modifications concurrentes, définir
clairement qui gère une installation et sa source de configuration avant de
la modifier. Un chart n'est pas automatiquement sûr ou adapté à la
production.

## Vérifications avant la mise en place

- [ ] Les machines, leurs ressources, les accès et le réseau sont identifiés.
- [ ] La distribution, les versions compatibles et la méthode d'installation
      sont choisies.
- [ ] Les besoins de disponibilité, de stockage et de sauvegarde sont définis.
- [ ] Les accès à l'API, les droits et la protection des secrets sont prévus.
- [ ] La connectivité aux registres d'images et la confiance TLS sont prévues
      pour les nœuds concernés.
- [ ] Les charts et leurs sources sont choisis, et la responsabilité de leur
      gestion est définie si Helm est utilisé.
- [ ] Les tests du réseau, du stockage, de la restauration et du fonctionnement
      des applications sont planifiés après installation.

## À retenir

Kubernetes orchestre les applications à partir d'un état souhaité ; K3s est
une distribution Kubernetes ; Helm aide à préparer et gérer des installations
à l'aide de charts. Leur mise en place doit être accompagnée de choix
explicites sur les accès, le stockage, la disponibilité et la reprise.
