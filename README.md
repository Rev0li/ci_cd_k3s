# Guide général d'installation et de déploiement CI/CD

Ce guide présente, étape par étape, comment construire une chaîne CI/CD et
GitOps autour de Kubernetes. Il s'appuie sur une expérience de mise en place,
mais ne décrit pas une entreprise, une application ou une infrastructure
particulière.

Il s'adresse aux personnes qui souhaitent comprendre le rôle des outils, leurs
relations et les étapes nécessaires pour installer, vérifier et exploiter une
chaîne de déploiement. Les exemples et paramètres devront être adaptés à
l'environnement cible.

## Comment lire ce guide ?

1. Consulter le [parcours de mise en place](parcours.md) pour comprendre
   l'ordre proposé et les dépendances entre les étapes.
2. Lire le chapitre [Architecture et prérequis](architecture-et-prerequis.md),
   puis les chapitres par technologie, qui seront rédigés et validés
   progressivement.
3. Pour chaque installation, vérifier les prérequis, les versions compatibles,
   les réglages à adapter et les étapes de validation.

## Périmètre envisagé

Le guide abordera notamment les dépôts Git, Jenkins, Vault, Keycloak, K3s,
Helm, Argo CD, le déploiement GitOps, cert-manager et Prometheus. D'autres
produits pourront être mentionnés à titre d'exemple lorsque leur rôle dans la
chaîne le nécessite.

Une installation de démonstration n'est pas automatiquement adaptée à la
production : les choix de sécurité, de disponibilité, de sauvegarde et de
reprise devront être examinés pour chaque environnement.

## État du guide

Cette première étape fournit une page d'accueil, un sommaire, un parcours et
un chapitre d'introduction. Les chapitres techniques, les commandes
d'installation et la publication dans GitBook restent à réaliser. Le contenu
sera repris et généralisé à partir de la documentation existante, puis relu
étape par étape.

Ne pas ajouter de mots de passe, jetons, clés privées ou autres secrets à la
documentation ; utiliser des valeurs fictives et des paramètres à renseigner.
