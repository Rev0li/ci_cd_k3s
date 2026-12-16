# Configurer un socle commun avec Ansible

## Objectif et limites

Cet exercice **facultatif** complète les [premières vérifications Ansible](automatiser-verifications-ansible.md).
Il prépare un socle simple sur des VM **SLES 15 SP7 déjà disponibles** :

- créer un compte local nommé explicitement ;
- définir un fuseau horaire approuvé ;
- installer une liste explicite de paquets approuvés.

Contrairement à l'exercice précédent, **ce playbook modifie les VM et utilise
des privilèges d'administration**. Il ne configure ni clé SSH, ni mot de passe,
ni `sudo` pour le compte créé ; ce compte n'est donc pas automatiquement
utilisable pour une connexion distante. Il ne règle pas non plus la
synchronisation de l'heure, le pare-feu, K3s ou les sauvegardes.

Cette première version est **à relire et à tester sur une VM de test** : sa
compatibilité avec les versions d'Ansible et de SLES de votre environnement
n'a pas encore été vérifiée. Ne pas l'utiliser en production sans adaptation
et validation.

## 1. Prérequis

- Avoir terminé les [vérifications des VM](preparer-vm-linux.md) et
  [l'exercice Ansible précédent](automatiser-verifications-ansible.md).
- Disposer d'une machine de contrôle Linux avec une version d'Ansible
  compatible, d'un inventaire adapté et d'un accès SSH vérifié aux VM.
- Disposer d'une version approuvée de la collection `community.general`
  compatible avec Ansible : le module `community.general.zypper` n'est pas
  inclus dans `ansible-core`. Le binaire `zypper` doit être disponible sur
  les VM. Voir la [documentation du module](https://docs.ansible.com/projects/ansible/latest/collections/community/general/zypper_module.html).
- Disposer sur les cibles d'un compte d'exécution personnel et autorisé à
  utiliser `sudo`, ainsi que d'un accès de secours indépendant et testé.
- Vérifier les dépôts de paquets SLES, leur enregistrement, la connectivité
  et les règles de maintenance avec les administrateurs responsables.
- Définir les machines autorisées, le nom du compte, le fuseau et la liste
  des paquets. Vérifier si le compte existe déjà : l'exemple peut agir sur un
  compte existant portant ce nom. Ne pas cibler un compte système ou utilisé
  pour l'administration.
- Prévoir la sauvegarde et la marche arrière appropriées à l'environnement.
  La suppression d'un compte ou d'un paquet peut entraîner une perte de
  données ou perturber d'autres services : ne pas l'effectuer automatiquement.

Sur la machine de contrôle, vérifier la collection et la documentation du
module avant de poursuivre :

```bash
ansible-galaxy collection list community.general
ansible-doc community.general.zypper
```

Si la collection ou le module manque, installer une version approuvée et
compatible selon la procédure de votre organisation, puis relancer ces
vérifications. Contrôler aussi les prérequis du module sur les cibles.

## 2. Préparer les fichiers

Les exemples versionnés sont [socle-vm.yml](exemples/ansible/socle-vm.yml)
et [socle.exemple.yml](exemples/ansible/socle.exemple.yml). Ils utilisent le
groupe `k3s` de l'inventaire de l'exercice précédent.

Depuis la **racine d'une copie locale du dépôt sur la machine de contrôle**,
utiliser un nouveau répertoire privé. La commande `mkdir` échoue si ce
répertoire existe déjà : choisir alors un autre nom plutôt que d'écraser des
fichiers existants.

```bash
mkdir -m 700 "$HOME/ci-cd-socle" &&
cp exemples/ansible/socle-vm.yml "$HOME/ci-cd-socle/" &&
cp exemples/ansible/socle.exemple.yml "$HOME/ci-cd-socle/socle.yml" &&
cd "$HOME/ci-cd-socle"
```

Placer dans ce répertoire une **copie privée** de l'inventaire déjà adapté
de l'exercice précédent, nommée `inventaire.yml`. Vérifier qu'elle ne contient
que des cibles autorisées et aucun secret. Adapter ensuite `socle.yml` :

| Paramètre | Valeur à définir |
| --- | --- |
| `socle_utilisateur` | Nom d'un compte local non privilégié, distinct du compte d'administration. La valeur fictive est refusée par le playbook. |
| `socle_fuseau` | Fuseau valide et approuvé, par exemple `Europe/Paris` si pertinent. |
| `socle_paquets` | Liste YAML non vide de noms de paquets autorisés. `curl` est un exemple : le conserver seulement s'il est approuvé et disponible. |

Ne pas ajouter de mots de passe, de clés privées ou d'adresses internes au
dépôt public. Les variables de l'exercice ne contiennent pas de secrets.

## 3. Contrôler et prévisualiser

Toutes les commandes suivantes s'exécutent depuis le répertoire de travail sur
la **machine de contrôle**. Remplacer `serveur-k3s` par l'alias exact d'une
VM de test autorisée. Examiner les cibles et la syntaxe :

```bash
ansible-inventory -i inventaire.yml --graph
ansible-playbook -i inventaire.yml socle-vm.yml --syntax-check -e @socle.yml
ansible-playbook -i inventaire.yml socle-vm.yml --list-hosts --limit serveur-k3s -e @socle.yml
```

Vérifier que la liste contient uniquement la VM souhaitée, que `socle.yml`
contient les valeurs approuvées et que toutes les commandes réussissent.
Demander ensuite une prévisualisation :

```bash
ansible-playbook -i inventaire.yml socle-vm.yml --limit serveur-k3s -e @socle.yml --check --diff --ask-become-pass
```

`--ask-become-pass` demande le mot de passe d'élévation localement si nécessaire ;
ne pas le saisir dans un fichier ou la ligne de commande. Examiner les sorties
et ne pas les publier : elles peuvent contenir des informations internes.

**Limite importante :** `--check` est une simulation dépendant des modules,
pas une garantie ni une transaction. Ici, le fuseau actuel et celui demandé
sont affichés, mais la tâche qui le modifie est volontairement ignorée en
mode simulation ; le nombre `changed` ne prédit donc pas ce changement.
Des opérations temporaires ou de lecture peuvent quand même avoir lieu.
Résoudre toute erreur et obtenir l'approbation avant l'application.

## 4. Appliquer et vérifier

Sur la **seule VM de test approuvée**, après examen du résultat :

```bash
ansible-playbook -i inventaire.yml socle-vm.yml --limit serveur-k3s -e @socle.yml --ask-become-pass
```

Le récapitulatif doit présenter `failed=0` et `unreachable=0` pour la VM
attendue. Sur cette VM, vérifier avec les valeurs choisies :

```bash
getent passwd NOM_DU_COMPTE
timedatectl status
rpm -q NOM_DU_PAQUET
```

Remplacer les noms en majuscules par le compte et chaque paquet approuvés.
Vérifier que le compte existe et que son identité et ses droits sont
conformes à la politique locale, que le fuseau affiché est correct et que
chaque paquet est installé. Ces commandes ne prouvent pas que la
synchronisation de l'heure fonctionne ni que les applications sont saines.

Relancer ensuite le playbook sur **la même VM** : sans modification externe
ni mise à jour des paquets, les tâches de configuration devraient indiquer
`changed=0` au récapitulatif. Examiner toute différence ou erreur. Après
validation explicite, répéter la simulation puis l'application avec un
`--limit` adapté à chaque autre VM autorisée.

## 5. Échec et retour arrière

Le playbook traite les VM une par une et arrête le lot en cas d'erreur, mais
il n'annule pas les tâches déjà effectuées. En cas d'échec, arrêter, examiner
les résultats, vérifier l'état réel et consulter le responsable avant de
reprendre.

Revenir au fuseau précédent, retirer un paquet ou un compte ne doit se faire
qu'après analyse des dépendances, des données et des droits. Conserver les
valeurs initiales et utiliser la procédure de changement et de restauration
approuvée ; il n'existe pas ici de retour arrière automatique sûr.

## Avant de continuer

- [ ] Les cibles, paramètres et changements ont été vérifiés et approuvés.
- [ ] L'application et les contrôles ont réussi sur une VM de test.
- [ ] Une seconde exécution ne produit aucun changement inattendu.
- [ ] Les écarts, les opérations restantes et les limites sont documentés.
