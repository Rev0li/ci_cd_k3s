# Infrastructure et automatisation : Terraform et Ansible

## Objectif

Comprendre comment préparer une infrastructure et configurer des machines
de manière reproductible. Ce chapitre présente les rôles de Terraform et
d'Ansible ainsi que leurs limites. Il ne suppose pas de fournisseur
d'infrastructure particulier.

Les procédures, exemples de code et adaptations à un environnement précis
seront abordés dans les parcours techniques et la mise en application.

## Pourquoi automatiser ?

Une chaîne CI/CD et un cluster Kubernetes reposent sur des ressources :
machines, réseau, stockage, comptes et logiciels. Les préparer uniquement à
la main peut devenir difficile à répéter et à vérifier lorsque leur nombre
augmente.

L'**infrastructure as code** ou **IaC** consiste à décrire et gérer tout ou
partie de ces ressources à l'aide de fichiers versionnés. Cela permet de
relire les modifications, de partager les choix et de reproduire une
configuration, sous réserve que les prérequis soient les mêmes.

L'automatisation ne garantit pas à elle seule une infrastructure correcte
ou sécurisée : les changements doivent être examinés, testés et adaptés à
l'environnement.

## Terraform et Ansible : deux rôles complémentaires

| Outil | Rôle courant | Exemple |
| --- | --- | --- |
| **Terraform** | Décrire et gérer des ressources auprès d'un service compatible. | Créer des machines virtuelles et des ressources réseau chez un fournisseur pris en charge. |
| **Ansible** | Exécuter des tâches pour configurer des machines ou des services. | Installer des paquets et préparer la configuration de machines existantes. |

Cette distinction aide à comprendre leur usage, mais elle n'est pas absolue :
les capacités dépendent des fournisseurs, des modules et de la configuration
choisie. Ils peuvent être utilisés séparément ou ensemble.

Par exemple, une organisation peut utiliser Terraform pour créer les machines,
puis Ansible pour les préparer. Une autre peut recevoir des machines déjà
fournies par une équipe d'infrastructure et n'utiliser qu'Ansible, voire
effectuer certaines étapes manuellement.

## Comment fonctionne Terraform ?

Terraform lit une configuration qui décrit les ressources souhaitées et
utilise un **provider** — un connecteur adapté à un service — pour interagir
avec ce service.

Son fonctionnement habituel se déroule ainsi :

1. Décrire les ressources souhaitées dans une configuration versionnée.
2. Préparer les providers nécessaires et l'accès au service concerné.
3. Examiner un **plan**, qui présente les actions proposées, notamment les
   créations, modifications ou suppressions.
4. Approuver et appliquer les changements lorsque les vérifications sont
   satisfaisantes.
5. Vérifier le résultat et conserver les informations nécessaires aux
   prochaines opérations.

Terraform utilise un fichier d'**état** (*state*) pour associer les ressources
décrites à celles qu'il gère. Cet état doit être protégé : il peut contenir
des informations sensibles, même si certaines valeurs sont masquées à
l'affichage. En équipe, un stockage partagé adapté, des droits restreints,
des sauvegardes et, lorsque le backend le permet, un verrouillage aident à
éviter les modifications concurrentes.

Un plan peut prévoir la suppression ou le remplacement d'une ressource : il
doit être relu avant application. Le résultat réel et d'éventuelles
modifications faites hors Terraform doivent aussi être vérifiés.

## Comment fonctionne Ansible ?

Ansible exécute des tâches décrites dans des **playbooks** sur des machines
ou services ciblés. Un **inventaire** indique les cibles et peut les
organiser en groupes. Des variables permettent d'adapter la configuration à
chaque groupe ou environnement.

Pour des machines Linux, Ansible se connecte souvent par SSH depuis une
machine de contrôle ; d'autres connexions sont possibles selon les cibles et
la configuration. Il faut prévoir les accès réseau et les droits nécessaires.

Les tâches sont généralement conçues pour être **idempotentes** : les
réexécuter sur un système déjà dans l'état attendu ne devrait pas provoquer
de changement inutile. Ce comportement dépend toutefois des modules et de
la manière dont les tâches sont écrites ; il n'est pas garanti pour chaque
commande ou script.

## Exemple de préparation d'un cluster

```text
Choix des besoins : machines, réseau, stockage et accès
        |
        v
Terraform, si l'infrastructure est compatible :
création des ressources nécessaires
        |
        v
Ansible, si retenu :
préparation et configuration des machines
        |
        v
Installation et validation de K3s
```

Il s'agit d'un parcours possible, pas d'une obligation. Avant d'installer
K3s, les machines peuvent aussi être préparées par une autre équipe ou une
autre méthode. La création d'une machine ne confirme pas à elle seule que
ses accès, son stockage, sa sécurité et sa configuration sont prêts.

## Sécurité et exploitation

- Versionner les configurations et les faire relire avant application ;
  distinguer les accès et les paramètres des différents environnements.
- Accorder aux identités techniques les droits nécessaires, sans utiliser
  par défaut des comptes administrateur partagés.
- Ne pas placer de secrets en clair dans les dépôts, les exemples ou les
  journaux. Protéger les fichiers d'état, inventaires et sauvegardes selon
  les données qu'ils contiennent.
- Vérifier les conséquences d'un changement, notamment les destructions et
  remplacements possibles ; prévoir une validation humaine lorsque nécessaire.
- Fixer et maintenir les versions d'outils, providers et dépendances selon
  une politique adaptée à l'environnement.
- Prévoir la sauvegarde, la restauration et la gestion des modifications
  effectuées en dehors de l'automatisation.

Le chapitre [Identités et secrets](identites-et-secrets.md) présente les
principes généraux de gestion des accès et des informations sensibles.

## Vérifications avant la mise en place

- [ ] Les ressources nécessaires et leurs responsables sont identifiés.
- [ ] La compatibilité des outils avec l'infrastructure et les services
      concernés est vérifiée.
- [ ] Les machines à configurer, leurs accès réseau et les droits requis sont
      identifiés.
- [ ] Les environnements, les règles de revue et les autorisations
      d'application des changements sont définis.
- [ ] Le stockage et la protection de l'état Terraform, si utilisé, sont
      prévus avec une solution adaptée au travail en équipe.
- [ ] Les sauvegardes, la reprise et la gestion des changements non automatisés
      sont prévues.

## À retenir

Terraform aide à gérer des ressources auprès de services compatibles ; Ansible
aide à configurer des machines et services. Leur combinaison peut faciliter
la préparation de la plateforme, mais reste facultative et doit être adaptée
à l'infrastructure, aux droits disponibles et aux besoins de l'équipe.
