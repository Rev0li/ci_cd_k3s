# Automatiser les premières vérifications avec Ansible

## Objectif et périmètre

Ce premier exercice technique **facultatif** utilise Ansible pour relever des
informations de base sur des VM SLES 15 SP7 déjà disponibles. Il complète la
[préparation manuelle des VM](preparer-vm-linux.md) ; il n'installe ni K3s ni
paquets, et ne modifie pas volontairement leur configuration.

L'exemple montre un inventaire et un playbook simples à adapter. Il ne valide
pas à lui seul la capacité disque, le réseau, les sauvegardes ni la
compatibilité des composants. Les contrôles manuels restent nécessaires.

**Statut :** exemple à relire et à tester dans l'environnement cible ; il
n'est pas présenté comme validé sur SLES 15 SP7 ou prêt pour la production.

## 1. Prérequis

- Les VM sont inventoriées et autorisées pour cet exercice ; leurs noms et
  adresses réels sont connus.
- Une **machine de contrôle Linux** distincte ou adaptée à cet usage dispose
  d'Ansible et d'un client SSH. Toutes les commandes de cette page sont
  exécutées **depuis cette machine**, pas depuis les VM cibles.
- La version d'Ansible retenue est compatible avec le Python installé sur la
  machine de contrôle et avec celui des VM. Les modules utilisés ici requièrent
  Python sur les cibles. Vérifier les versions supportées dans la
  [documentation Ansible](https://docs.ansible.com/projects/ansible-core/).
- Un compte autorisé sur chaque VM peut se connecter en SSH avec une clé
  privée protégée. La vérification des clés d'hôte SSH reste active :
  comparer les empreintes avec une source fiable avant d'accepter une clé.
- Les flux réseau et les droits sont approuvés. L'exercice ne demande pas
  `sudo` ; il ne faut pas utiliser de compte administrateur partagé.

Sur la machine de contrôle, vérifier que les outils sont disponibles :

```bash
ansible --version
ansible-playbook --version
ssh -V
```

Relever la version d'Ansible et vérifier sa compatibilité avant de continuer.
Si une commande manque, installer la version approuvée selon la procédure de
votre organisation ; ce chapitre ne prescrit pas encore sa méthode
d'installation.

## 2. Préparer l'inventaire

Les fichiers d'exemple fournis sont :

- [inventaire.exemple.yml](exemples/ansible/inventaire.exemple.yml) : deux
  cibles fictives regroupées sous `k3s` ;
- [verifier-vm.yml](exemples/ansible/verifier-vm.yml) : le playbook de relevé.

Les adresses `192.0.2.10` et `192.0.2.11` sont réservées à la documentation ;
elles ne désignent pas vos VM. Depuis la **racine d'une copie locale de ce
dépôt sur la machine de contrôle**, créer une copie de travail privée.
Si les fichiers existent déjà dans ce répertoire, `cp` peut les écraser :
utiliser un autre répertoire ou sauvegarder les fichiers avant ces commandes.

```bash
mkdir -p "$HOME/ci-cd-ansible"
chmod 700 "$HOME/ci-cd-ansible"
cp exemples/ansible/inventaire.exemple.yml "$HOME/ci-cd-ansible/inventaire.yml"
cp exemples/ansible/verifier-vm.yml "$HOME/ci-cd-ansible/verifier-vm.yml"
cd "$HOME/ci-cd-ansible"
```

Adapter `inventaire.yml` avec un éditeur :

1. Remplacer les adresses fictives par les noms DNS ou adresses autorisés.
2. Remplacer `utilisateur_a_remplacer` par le compte SSH autorisé.
3. Retirer ou ajouter des machines dans le groupe `k3s` selon l'inventaire
   approuvé. Les noms `serveur-k3s` et `agent-k3s` sont des alias Ansible.

La clé privée doit rester dans un emplacement protégé, hors du dépôt. Le
client SSH peut utiliser sa configuration habituelle ou un agent SSH
approuvé. Ne pas inscrire de mot de passe, de jeton ou de clé privée dans
l'inventaire ; conserver les adresses et noms internes hors du dépôt public.

## 3. Contrôler les cibles et la connexion

Les commandes suivantes s'exécutent depuis le répertoire de travail créé à
l'étape précédente. Avant toute exécution sur les VM, afficher les cibles :

```bash
ansible-inventory -i inventaire.yml --graph
ansible-playbook -i inventaire.yml verifier-vm.yml --syntax-check
ansible-playbook -i inventaire.yml verifier-vm.yml --list-hosts
```

Vérifier que le groupe `k3s` contient **uniquement** les machines autorisées
et que le contrôle de syntaxe réussit. Une liste vide, une cible inattendue
ou une erreur doit être corrigée avant de continuer.

Tester d'abord une seule VM, en remplaçant `serveur-k3s` par un alias
réellement présent dans l'inventaire :

```bash
ansible -i inventaire.yml serveur-k3s -m ansible.builtin.ping
```

Une réponse `pong` confirme que la connexion et l'exécution du module Python
ont fonctionné pour cette cible. Ce n'est pas un ping réseau ICMP et ce test
ne valide pas les applications ni l'ensemble des flux.

## 4. Exécuter le playbook

Commencer sur la même cible, puis, seulement si le résultat est satisfaisant
et que toutes les cibles ont été autorisées, lancer sur le groupe :

```bash
ansible-playbook -i inventaire.yml verifier-vm.yml --limit serveur-k3s
ansible-playbook -i inventaire.yml verifier-vm.yml
```

Adapter l'alias de `--limit` si nécessaire. Pour chaque cible, le résultat
doit afficher la distribution, sa version, le noyau, la mémoire et le
gestionnaire de services. Le récapitulatif doit indiquer `failed=0` et
`unreachable=0` pour les machines attendues. Comparer les valeurs aux
attendus, notamment SLES 15 SP7 ; l'exemple **affiche** les faits mais ne
vérifie pas automatiquement la conformité.

Le playbook ne demande pas de modification de configuration. Ansible peut
néanmoins créer des fichiers temporaires sur les cibles pour exécuter ses
modules : il ne s'agit pas d'une opération strictement sans écriture.

## 5. Diagnostic et sécurité

| Symptôme | Vérifications à effectuer |
| --- | --- |
| Cible absente ou inattendue | Groupe et indentation de l'inventaire, nom passé à `--limit`. |
| `UNREACHABLE` | Nom ou adresse, réseau, accès SSH et clé d'hôte ; consulter l'erreur avant de modifier la configuration. |
| Authentification SSH refusée | Compte, clé autorisée et droits selon la politique de l'environnement. |
| Échec du module ou de la collecte des faits | Python présent sur la cible, versions compatibles et message d'erreur. |
| Valeur différente de l'attendu | Vérifier la machine ciblée et l'inventaire avant d'envisager une modification. |

Ne pas désactiver le contrôle des clés d'hôte pour contourner un échec.
Les sorties et journaux peuvent contenir des informations d'infrastructure :
ne pas les publier dans le dépôt public. Cet exemple ne nécessite aucun secret
applicatif ni privilège d'administration.

## Et Terraform ?

Les VM étant déjà fournies, Terraform n'est pas nécessaire pour cet exercice.
Un exemple de provisionnement dépendrait du fournisseur, de ses droits et de
la gestion de l'état : il sera traité séparément une fois ces choix connus.
Ne pas importer ou modifier des VM existantes avec Terraform sans procédure
approuvée et revue du plan.

## Avant de continuer

- [ ] L'inventaire local ne contient que les cibles autorisées et aucun secret.
- [ ] Les versions et accès SSH ont été vérifiés sur la machine de contrôle.
- [ ] Le playbook a été testé sur une cible puis, si autorisé, sur les autres.
- [ ] Les résultats sont examinés et les écarts sont traités.
- [ ] Les autres contrôles de [préparation des VM](preparer-vm-linux.md)
      restent effectués ou planifiés.
