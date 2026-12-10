# Préparer les machines virtuelles Linux

## Objectif et périmètre

Cette première étape du parcours technique aide à inventorier et vérifier des
machines virtuelles avant d'y installer les composants de la plateforme. Elle
ne crée pas les VM et ne modifie pas leur configuration.

Le fil conducteur utilise **SUSE Linux Enterprise Server (SLES) 15 SP7** et
des VM déjà disponibles. Les commandes ci-dessous sont destinées à être
exécutées sur chaque VM Linux concernée, dans un terminal distant ou local.
Certaines vérifications peuvent nécessiter les droits de l'administrateur.

Le choix de SP7 s'appuie sur l'expérience d'un POC réalisé avec cette version.
Cela ne valide pas automatiquement les étapes de ce guide générique ni leur
compatibilité avec un autre environnement. Avant toute installation, vérifier
le support et les mises à jour de SLES, ainsi que la compatibilité des versions
retenues pour les composants.

## 1. Définir les machines et leurs responsabilités

Établir un inventaire adapté à l'environnement. Pour un laboratoire, on peut
envisager une VM pour Jenkins et plusieurs VM pour un cluster K3s ; le nombre
de machines et la place des autres services sont à décider selon les besoins.

| Information | À renseigner pour chaque VM |
| --- | --- |
| Rôle | Jenkins, serveur K3s, agent K3s ou autre service. |
| Identification | Nom d'hôte et adresse réseau ; responsable de la machine. |
| Système | Version et niveau de mise à jour ; accès aux dépôts de paquets. |
| Ressources | Nombre de CPU, mémoire, stockage et espace disponible. |
| Accès | Compte d'administration, méthode de connexion et droits accordés. |
| Exploitation | Sauvegarde, surveillance, fenêtre de maintenance et reprise. |

Une architecture de laboratoire n'est pas nécessairement adaptée à la
production. Un seul serveur K3s, par exemple, constitue un point de
défaillance ; des sauvegardes ne le rendent pas hautement disponible.

## 2. Vérifier le système et les ressources

Sur **chaque VM**, exécuter les commandes suivantes en lecture seule :

```bash
cat /etc/os-release
hostname
uname -r
nproc
free -h
df -h
```

| Commande | Contrôle |
| --- | --- |
| `cat /etc/os-release` | Vérifier le produit et sa version, notamment SLES 15 SP7. |
| `hostname` | Identifier la machine ; vérifier que son nom est distinct et correspond à l'inventaire. |
| `uname -r` | Relever la version du noyau ; vérifier sa compatibilité avant installation. |
| `nproc` et `free -h` | Relever les CPU disponibles et la mémoire ; prévoir une marge pour le système et les services. |
| `df -h` | Relever l'espace disponible sur les systèmes de fichiers utilisés. |

Ces commandes montrent l'état actuel, pas les performances garanties ou
la capacité future. Dimensionner les VM selon les charges, les données
conservées et les recommandations des versions d'outils choisies. Vérifier
les volumes et points de montage destinés aux données avant installation :
un grand volume libre ailleurs ne signifie pas que le répertoire utilisé par
un service dispose de cet espace.

## 3. Vérifier le réseau et les accès

Sur chaque VM, relever les adresses et la route par défaut :

```bash
ip address
ip route
```

Puis, pour chaque nom réel à tester, remplacer l'exemple ci-dessous par un
nom choisi dans l'inventaire :

```bash
getent hosts exemple.invalid
```

`exemple.invalid` est un nom fictif : son échec est attendu s'il n'est pas
remplacé. Une réponse de `getent` montre que le nom a été résolu par les
sources configurées sur la machine, mais ne prouve pas qu'un service est
accessible. Une absence de réponse ou une commande en erreur doit être
examinée avant de continuer.

Avec les responsables du réseau et des services, vérifier et documenter :

- les noms et adresses utilisés entre machines, ainsi que l'accès
  d'administration autorisé ;
- les flux nécessaires vers les dépôts de paquets, Git et le registre
  d'images, puis entre les composants qui seront installés ;
- les règles de pare-feu, les ports et protocoles nécessaires selon les
  versions et choix de configuration retenus ;
- l'existence éventuelle d'un proxy, les exceptions nécessaires et leur
  configuration pour chaque service concerné ;
- la confiance dans les autorités de certification utilisées pour les
  connexions TLS.

Tester les connexions depuis chaque source concernée lorsque les services
cibles sont disponibles. Ne pas désactiver le pare-feu ou la vérification TLS
pour contourner un échec : identifier le flux ou la configuration à corriger
avec les responsables concernés.

## 4. Vérifier l'heure et les mises à jour

Sur chaque VM :

```bash
date -u
timedatectl status
```

Comparer l'heure avec une source fiable et vérifier l'état de synchronisation
indiqué. Si la synchronisation n'est pas active ou n'est pas confirmée,
vérifier le service de temps utilisé et sa configuration avec l'administrateur.
Une heure incorrecte peut notamment rendre les certificats et les journaux
difficiles à utiliser.

Vérifier également auprès de l'administrateur que les VM peuvent recevoir
leurs mises à jour et accéder aux dépôts de paquets autorisés. Planifier les
mises à jour et redémarrages selon les règles de l'environnement ; cette page
ne les lance pas.

## 5. Préparer l'automatisation

Les VM étant déjà fournies, **Terraform n'est pas un prérequis** ici. Si la
plateforme de virtualisation dispose d'un provider adapté, il pourra servir à
gérer des ressources dans un exercice distinct, après validation des droits
et de la gestion de l'état.

**Ansible est facultatif** pour la suite. S'il est retenu, prévoir une machine
de contrôle, un inventaire, une connectivité vers les VM et des identités
techniques limitées. Les versions, les droits et la méthode d'authentification
seront précisés avant de créer un playbook. Ne pas placer de secrets dans
l'inventaire ou les exemples versionnés.

## 6. Contrôles avant de poursuivre

- [ ] Le rôle, le responsable et les accès de chaque VM sont documentés.
- [ ] SLES 15 SP7, les mises à jour et la compatibilité des versions prévues
      ont été vérifiés ; les écarts sont traités.
- [ ] CPU, mémoire, espace disque et emplacements de stockage sont suffisants
      pour les besoins retenus.
- [ ] Noms, adresses, résolution, accès réseau, proxy et confiance TLS sont
      vérifiés ou leurs tests sont planifiés pour les services pas encore installés.
- [ ] L'heure et sa synchronisation sont vérifiées.
- [ ] Les sauvegardes, la supervision et la procédure de reprise des VM sont
      définies.
- [ ] L'utilisation éventuelle d'Ansible ou de Terraform et leurs droits sont
      décidés sans imposer de fournisseur.

En cas d'écart, documenter le point bloquant et le résoudre avec le
responsable concerné avant l'installation. Les pages suivantes détailleront
la préparation et le déploiement des composants.

## Limites de cette première version

Les commandes sont des vérifications génériques à relire et à tester sur une
VM de l'environnement cible ; leur exécution et la compatibilité SLES 15 SP7
n'ont pas encore été validées dans le cadre de ce guide. Ne pas publier de
résultats contenant des adresses internes, identifiants ou autres données
sensibles dans ce dépôt public.
