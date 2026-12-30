# Parcours de mise en place

Ce parcours propose un ordre de lecture et de mise en place pour une chaîne
CI/CD et GitOps. Il ne constitue pas encore une procédure d'installation :
chaque étape fera l'objet d'un chapitre à rédiger et à valider.

L'ordre exact dépend des services déjà disponibles et des contraintes de
l'environnement. Certains composants peuvent être préparés en parallèle.

## 1. Comprendre l'architecture et préparer l'environnement

Définir l'objectif, les environnements, les flux entre composants et les
responsabilités de chacun. Identifier les machines, les accès réseau, les
ressources, le DNS, les certificats et les exigences de sécurité.

## 2. [Organiser les dépôts et les images](depots-git-et-registre.md)

Préparer un dépôt de code, un dépôt de configuration GitOps et un registre
d'images. Définir les accès nécessaires ainsi qu'une stratégie de versions
et d'images immuables.

## 3. [Gérer les identités et les secrets](identites-et-secrets.md)

Présenter le rôle d'un fournisseur d'identité tel que Keycloak et d'un coffre
de secrets tel que Vault. Définir les méthodes d'authentification, les droits
minimaux, le stockage des secrets et les procédures de reprise.

## 4. [Mettre en place l'intégration continue](integration-continue-jenkins.md)

Installer et configurer Jenkins, puis construire un pipeline capable de
récupérer du code, d'exécuter les vérifications nécessaires et de produire
une image. Décrire le déclenchement et la publication dans le registre.

Avant de préparer les machines, découvrir les possibilités
d'[automatisation de l'infrastructure avec Terraform et Ansible](infrastructure-terraform-ansible.md).
Ces outils restent facultatifs selon l'environnement.

## 5. [Installer et valider Kubernetes](kubernetes-k3s-helm.md)

Préparer les machines, installer K3s et vérifier le fonctionnement des nœuds,
du réseau et du stockage. Présenter les sauvegardes et tester la restauration
en tenant compte des limites de stockage et de disponibilité.

## 6. [Préparer le déploiement GitOps](gitops-argocd-promotions.md)

Installer Helm et Argo CD, préparer les accès aux dépôts et configurer une
première synchronisation. Expliquer comment les manifests et les valeurs
propres aux environnements sont organisés, par exemple avec Kustomize.

Dès qu'Argo CD fonctionne, [déclarer les composants de la plateforme dans
Git](plateforme-gitops.md) : les étapes suivantes — supervision, secrets,
certificats — sont alors installées par Argo CD plutôt qu'à la main.

## 7. [Déployer une application et gérer les promotions](gitops-argocd-promotions.md)

Relier la construction de l'image, la mise à jour du dépôt GitOps et la
synchronisation par Argo CD. Définir les contrôles et les validations pour
promouvoir une même version entre les environnements, ainsi que le retour
arrière.

## 8. [Sécuriser les accès et les certificats](certificats-et-acces.md)

Décrire l'authentification et les autorisations des outils, l'injection des
secrets, puis la gestion des certificats avec cert-manager et, si nécessaire,
une autorité de certification telle que Vault PKI. Ces sujets doivent être
pris en compte dès la conception, même si leurs détails sont présentés ici.

## 9. [Superviser et exploiter](observabilite-prometheus-grafana.md)

Installer et valider la collecte de métriques avec Prometheus, puis traiter
les tableaux de bord et les alertes selon les besoins. Documenter les
opérations courantes, les sauvegardes, les restaurations et les limites de
l'architecture retenue.

## Pour chaque futur chapitre

Chaque chapitre devra expliquer l'objectif, les prérequis, les choix à
effectuer, la mise en place, les vérifications, les problèmes courants et les
limites. Les exemples utiliseront des noms et des valeurs fictifs à adapter.
