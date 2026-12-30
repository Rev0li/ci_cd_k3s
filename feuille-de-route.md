# Feuille de route de la documentation

Cette feuille de route est un **sommaire cible évolutif**, pas une liste
d'engagements ni un suivi des déploiements d'une infrastructure particulière.
Elle permet de choisir les prochains sujets et de voir où en est leur rédaction.
Le [sommaire](SUMMARY.md), lui, ne référence que les pages disponibles.

## Comment suivre l'avancement

- **À rédiger** : le sujet est prévu, mais son contenu n'est pas encore prêt.
- **À relire** : une première version existe et attend une validation ou des
  ajustements.
- **Validé** : le contenu a été relu et accepté pour cette étape ; il pourra
  néanmoins évoluer.

Une ligne peut représenter plusieurs pages : son statut concerne l'ensemble
du sujet décrit, pas seulement la présence d'un outil dans une page.

## 1. Comprendre

Parcours accessible aux débutants : rôles des outils, relations entre eux et
choix à effectuer.

| Sujet | État |
| --- | --- |
| [Architecture et prérequis](architecture-et-prerequis.md) | Validé |
| [Dépôts Git et registre d'images](depots-git-et-registre.md) | Validé |
| [Identités et secrets : principes, Keycloak et Vault](identites-et-secrets.md) | Validé |
| [Intégration continue et Jenkins](integration-continue-jenkins.md) | Validé |
| [Infrastructure et automatisation : Terraform et Ansible](infrastructure-terraform-ansible.md) | Validé |
| [Kubernetes, K3s et Helm](kubernetes-k3s-helm.md) | Validé |
| [GitOps, Argo CD et promotion des versions](gitops-argocd-promotions.md) | Validé |
| [Certificats et gestion des accès](certificats-et-acces.md) | Validé |
| [Observabilité : métriques, Prometheus et Grafana](observabilite-prometheus-grafana.md) | Validé |

## 2. Installer et exploiter

Procédures techniques pour les personnes chargées de mettre en place et
d'administrer la plateforme.

| Sujet | État |
| --- | --- |
| [Préparer et vérifier les VM Linux](preparer-vm-linux.md) | Validé |
| [Automatiser les premières vérifications avec Ansible](automatiser-verifications-ansible.md) | Validé |
| Provisionner l'infrastructure avec Terraform selon le fournisseur choisi | À rédiger |
| [Configurer un socle commun avec Ansible](configurer-socle-ansible.md) | Validé |
| Installer et configurer Jenkins et un registre d'images | À rédiger |
| [Installer et valider K3s, le réseau et le stockage](installer-k3s-sles.md) | À relire |
| [Utiliser Helm pour installer et mettre à jour des composants](utiliser-helm.md) | Validé |
| [Installer Argo CD et configurer l'accès GitOps](installer-argocd.md) | À relire |
| [Gérer les composants de la plateforme en GitOps et reconstruire le cluster](plateforme-gitops.md) | À relire |
| Configurer Vault, Keycloak, les identités et les secrets | À rédiger |
| Gérer les certificats avec cert-manager et une autorité de certification | À rédiger |
| [Installer Prometheus et vérifier la collecte](installer-prometheus.md) | Validé |
| Installer Grafana, configurer tableaux de bord et alertes | À rédiger |
| Sauvegarder, restaurer, mettre à jour et diagnostiquer la plateforme | À rédiger |

## 3. Développer et déployer

Parcours technique destiné aux développeurs utilisant la chaîne, sans supposer
qu'ils administrent eux-mêmes tous ses composants.

| Sujet | État |
| --- | --- |
| Préparer, tester et conteneuriser une application | À rédiger |
| Écrire et comprendre un pipeline Jenkins | À rédiger |
| Gérer la configuration et utiliser les secrets sans les exposer | À rédiger |
| Proposer un déploiement, suivre sa synchronisation et promouvoir une version | À rédiger |
| Diagnostiquer une application et exposer ses métriques | À rédiger |

## 4. Mise en application

Parcours guidé de bout en bout avec une application de démonstration générique,
envisagée à partir de l'application existante après vérification et adaptation.
Les étapes pourront être suivies progressivement dans un environnement de test.

| Sujet | État |
| --- | --- |
| Préparer une application de démonstration générique et ses prérequis | À rédiger |
| Lancer l'application localement et comprendre ses composants | À rédiger |
| Exécuter les tests et construire les images | À rédiger |
| Configurer Jenkins et publier les images | À rédiger |
| Déployer l'application et sa base dans K3s avec GitOps | À rédiger |
| Ajouter progressivement secrets, certificats et observabilité | À rédiger |
| Tester mise à jour, retour arrière et restauration de la base | À rédiger |

Terraform et Ansible seront présentés comme des possibilités complémentaires :
le parcours pratique ne doit pas dépendre obligatoirement d'un fournisseur
d'infrastructure particulier.

## Règles d'évolution

- Ajouter au [sommaire](SUMMARY.md) une page lorsqu'elle existe ; ne pas créer
  de liens vers des chapitres encore absents.
- Mettre à jour cette feuille de route au fil de la rédaction et de la relecture.
- Ajouter un template seulement lorsqu'il aide à mettre en pratique une étape ;
  préciser son objectif, ses prérequis, les paramètres à adapter, sa validation
  et ses limites. Ne jamais y inclure de secret réel.
- Éviter les doublons : les parcours peuvent renvoyer vers une page commune.
- Distinguer une configuration de démonstration d'une configuration adaptée
  à la production.
