# Dépôts Git et registre d'images

## Objectif

Préparer les emplacements et les accès nécessaires à une chaîne CI/CD et
GitOps. À la fin de ce chapitre, vous saurez distinguer le code, la
configuration de déploiement et les images construites, ainsi que les flux
entre ces éléments.

Ce chapitre aide à faire les choix et les vérifications initiales. Il ne
détaille pas l'installation d'un serveur Git ou d'un registre particulier ;
les procédures dépendent des produits et de l'environnement retenus.

## Les trois emplacements

| Emplacement | Contenu | Utilisation principale |
| --- | --- | --- |
| **Dépôt de code** | Code de l'application, tests et, selon l'organisation, définition du pipeline | Les développeurs proposent des changements ; Jenkins lit le code pour le construire et le tester. |
| **Dépôt GitOps** | Configuration Kubernetes et références aux images à déployer | Les changements sont examinés et versionnés ; Argo CD lit l'état souhaité pour le synchroniser avec le cluster. |
| **Registre d'images** | Images de conteneur produites par la construction | Jenkins publie une image ; les nœuds Kubernetes la récupèrent pour exécuter l'application. |

Un service Git et un registre peuvent être fournis par des produits distincts
ou par une même plateforme. Les droits et responsabilités restent néanmoins
différents. Plusieurs applications ou environnements peuvent partager ces
services si leur organisation et leurs droits le permettent.

## Comment les éléments travaillent ensemble

```text
Développeur
    |
    | propose du code
    v
Dépôt de code ---- lecture ----> Jenkins
                                   |
                                   | construit et publie
                                   v
                            Registre d'images
                                   ^
                                   | récupère l'image
                                   |
Dépôt GitOps ---- lecture ----> Argo CD ---- synchronise ----> Kubernetes
    ^
    |
    | référence l'image à déployer, après les validations nécessaires
    |
Pipeline ou personne autorisée
```

Le registre contient l'image ; le dépôt GitOps contient une **référence**
vers cette image, et non l'image elle-même. La mise à jour GitOps peut être
automatique ou passer par une proposition de modification à valider. Les
modalités de promotion et de synchronisation seront détaillées plus loin.

## 1. Organiser les dépôts

Une organisation simple pour débuter consiste à séparer :

- un dépôt de code, par exemple `application`, pour les sources et les tests ;
- un dépôt GitOps, par exemple `application-gitops`, pour la configuration
  de déploiement et les références d'images.

Ce n'est pas une obligation : un dépôt unique peut aussi convenir. La
séparation facilite cependant l'attribution de droits et la revue des
changements de déploiement indépendamment du code applicatif.

Avant de créer les dépôts, définir :

1. **Les responsables :** qui administre chaque dépôt et qui peut proposer,
   approuver ou fusionner les modifications.
2. **Les branches et validations :** où les changements sont proposés, quelles
   vérifications sont obligatoires et qui peut autoriser une fusion.
3. **Les environnements :** comment distinguer les configurations de
   développement, de test et de production, si ces environnements existent.
4. **La protection :** restrictions de fusion et de modification directe sur
   les branches sensibles, selon les possibilités du service Git choisi.
5. **La sauvegarde et la reprise :** copies indépendantes et procédure de
   restauration adaptées à la criticité des dépôts.

Une *pull request* ou *merge request* est une proposition de fusion permettant
de revoir un changement avant son intégration. Le nom et les options disponibles
dépendent de la plateforme Git.

## 2. Comprendre les références d'images

Une référence d'image indique notamment le registre, le nom de l'image et sa
version. Exemple fictif :

```text
registry.example.com/equipe/application:1.2.3
```

Ici, `registry.example.com` est le registre, `equipe/application` le nom de
l'image et `1.2.3` un **tag**. Le tag est une étiquette lisible, mais il peut
être déplacé vers une autre image si le registre l'autorise : le même tag ne
garantit donc pas toujours le même contenu.

Un **digest** identifie le contenu exact d'une image par son empreinte. Une
référence par digest a la forme suivante :

```text
registry.example.com/equipe/application@sha256:<digest>
```

`<digest>` est un emplacement à remplacer par une empreinte complète
réellement fournie par le registre ; l'exemple ne peut pas être utilisé tel
quel. Pour une promotion reproductible, conserver la référence exacte de
l'image validée et déployer ce même digest dans l'environnement suivant.
Définir également des règles de conservation afin que le registre ne supprime
pas une image encore déployée ou nécessaire à un retour arrière.

## 3. Préparer les accès et les flux

| Acteur | Accès à prévoir | Principe |
| --- | --- | --- |
| Développeurs | Dépôt de code et, selon leur rôle, dépôt GitOps | Accorder les droits correspondant aux responsabilités et aux règles de revue. |
| Jenkins | Lecture du code et publication dans le registre ; éventuellement proposition ou écriture dans GitOps | Utiliser des identités techniques distinctes et limiter les droits aux opérations nécessaires. |
| Argo CD | Lecture du dépôt GitOps | Préférer un accès en lecture seule lorsque cela suffit. |
| Nœuds Kubernetes | Lecture des images dans le registre | Prévoir l'authentification si le registre est privé et une connectivité depuis chaque nœud concerné. |

Vérifier la résolution DNS, les connexions réseau et la confiance dans les
certificats TLS entre chaque acteur et le service qu'il utilise. Un accès
fonctionnel depuis un poste ne prouve pas qu'il fonctionne depuis Jenkins,
Argo CD ou tous les nœuds du cluster. Les ports et réglages de proxy dépendent
de l'installation retenue.

Ne pas enregistrer d'identifiants, de jetons ou de fichiers de configuration
contenant des secrets dans les dépôts. Prévoir leur stockage et leur
renouvellement dans un mécanisme adapté ; la gestion des identités et des
secrets fera l'objet de l'étape suivante.

## 4. Vérifications avant de continuer

- [ ] Le service Git et le registre sont choisis, accessibles et leurs
      responsables sont identifiés.
- [ ] Les dépôts de code et GitOps sont créés, ou leur organisation est
      définie, avec des règles de revue adaptées.
- [ ] Le nommage des images, les tags, l'utilisation des digests et leur
      conservation sont définis.
- [ ] Les identités et droits nécessaires sont identifiés pour Jenkins,
      Argo CD et les nœuds Kubernetes.
- [ ] Les flux réseau et la confiance TLS sont documentés et testés depuis
      les composants déjà installés ; les autres tests sont planifiés après
      leur installation.
- [ ] Les sauvegardes et la restauration des dépôts et du registre sont
      prévues selon les besoins.

À ce stade, il n'est pas nécessaire que Jenkins, Argo CD ou Kubernetes soient
déjà installés. Leurs accès effectifs seront validés dans les chapitres
correspondants.

## Difficultés fréquentes

| Symptôme | Pistes à vérifier |
| --- | --- |
| Jenkins ne peut pas lire le dépôt | URL, résolution DNS, réseau, certificat de confiance et droits de son identité technique. |
| La publication de l'image échoue | Adresse du registre, accès réseau, certificat et droit de publication. |
| Argo CD ne lit pas le dépôt GitOps | URL, accès réseau, certificat et droit de lecture configuré. |
| Un pod ne récupère pas son image | Référence et disponibilité de l'image, accès au registre depuis le nœud, confiance TLS et authentification. |
| Une version déployée ne correspond pas à celle attendue | Référence dans GitOps, tag éventuellement modifié et digest réellement déployé. |

## À retenir

Le code, la configuration GitOps et les images remplissent trois rôles
distincts. Les relier exige des flux réseau, des identités et des droits
adaptés. Les chapitres suivants détailleront d'abord les identités et
secrets, puis la construction et le déploiement.
