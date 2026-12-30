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
   puis ceux sur les [dépôts Git et le registre d'images](depots-git-et-registre.md)
   et les [identités et secrets](identites-et-secrets.md), puis
   [l'intégration continue avec Jenkins](integration-continue-jenkins.md) et
   [l'automatisation avec Terraform et Ansible](infrastructure-terraform-ansible.md),
   [Kubernetes, K3s et Helm](kubernetes-k3s-helm.md),
   [GitOps, Argo CD et les promotions](gitops-argocd-promotions.md),
   [les certificats et la sécurisation des accès](certificats-et-acces.md), puis
   [l'observabilité avec Prometheus et Grafana](observabilite-prometheus-grafana.md).
   Les chapitres suivants seront rédigés et validés progressivement.
3. Consulter la [feuille de route](feuille-de-route.md) pour découvrir les
   parcours prévus et l'avancement de leur rédaction.
4. Commencer le parcours technique par la [préparation des VM Linux](preparer-vm-linux.md),
   puis, si souhaité, [automatiser les premières vérifications avec Ansible](automatiser-verifications-ansible.md)
   et [configurer un socle commun](configurer-socle-ansible.md), avant
   [d'installer et valider K3s sur SLES](installer-k3s-sles.md), puis
   [d'utiliser Helm](utiliser-helm.md),
   [d'installer Argo CD](installer-argocd.md),
   [de gérer la plateforme en GitOps](plateforme-gitops.md) et
   [d'installer Prometheus et vérifier la collecte](installer-prometheus.md).
   Pour chaque installation, vérifier les prérequis, les versions compatibles,
   les réglages à adapter et les étapes de validation.

## Périmètre envisagé

Le guide abordera notamment les dépôts Git, Jenkins, Vault, Keycloak, K3s,
Helm, Terraform, Ansible, Argo CD, le déploiement GitOps, cert-manager,
Prometheus et Grafana. D'autres produits pourront être mentionnés à titre
d'exemple lorsque leur rôle dans la chaîne le nécessite.

Une installation de démonstration n'est pas automatiquement adaptée à la
production : les choix de sécurité, de disponibilité, de sauvegarde et de
reprise devront être examinés pour chaque environnement.

## État du guide

Le guide contient une page d'accueil, un parcours et les premiers chapitres.
Les chapitres suivants et les procédures détaillées seront repris
et généralisés à partir de la documentation existante, puis relus étape par
étape.

Ne pas ajouter de mots de passe, jetons, clés privées ou autres secrets à la
documentation ; utiliser des valeurs fictives et des paramètres à renseigner.
