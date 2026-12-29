# Installer et valider un cluster K3s sur SLES

## Objectif et périmètre

Cette procédure décrit un **cluster de laboratoire** composé d'un serveur
K3s et de deux agents, sur des VM SUSE Linux Enterprise Server (SLES) déjà
préparées. Elle suppose **SLES 15 SP7** et s'appuie sur le parcours
[préparation des VM](preparer-vm-linux.md).

Un serveur unique constitue un point de défaillance : cet exemple **n'est pas
un cluster hautement disponible** et ne convient pas tel quel à la production.
La base de données embarquée par défaut est SQLite. La mise en place d'un
control plane hautement disponible avec etcd requiert une architecture
distincte et plusieurs serveurs ; elle n'est pas couverte ici.

**Statut :** procédure à relire et à tester sur des VM de laboratoire. La
documentation du POC existant utilise SLES 15 SP7, mais cette procédure
générique n'a pas encore été exécutée de bout en bout.

## 1. Prérequis

- Trois VM préparées, nommées de façon unique : une pour le serveur et deux
  pour les agents. Les noms et les adresses de ce guide sont fictifs.
- Un accès d'administration approuvé sur chaque VM et un accès d'administration
  au cluster depuis le serveur.
- Les noms DNS ou adresses du serveur et des agents, l'heure synchronisée,
  les ressources et l'espace de stockage adaptés à la charge prévue.
- Une version K3s stable, compatible avec SLES 15 SP7, **choisie et épinglée**
  pour les trois VM. Vérifier les notes de version et la politique de support
  au moment de l'installation ; ne pas utiliser implicitement `latest`.
- Un accès HTTPS approuvé aux sources officielles nécessaires pour télécharger
  l'installateur et les artefacts K3s. Si un proxy est requis, vérifier son
  fonctionnement avec les services concernés.
- Une politique de pare-feu appliquée par les responsables réseau. Ne pas
  désactiver le pare-feu pour faciliter l'installation.
- Une stratégie distincte de sauvegarde et de restauration pour le cluster
  et les données applicatives. Les sauvegardes ne sont pas configurées dans
  cette procédure.

K3s a des exigences minimales, mais celles-ci ne dimensionnent pas les
applications du cluster. Vérifier les recommandations officielles et
dimensionner selon les workloads réellement prévus.
La préparation des VM doit aussi tenir compte des prérequis du noyau et du
plugin réseau ; voir les
[notions sur les modules noyau](kubernetes-k3s-helm.md#modules-noyau-et-conteneurs).

## 2. Définir les flux réseau

Le backend réseau par défaut de K3s est Flannel VXLAN. Pour ce parcours,
faire valider au minimum les flux correspondant à cette configuration :

| Protocole | Port | Sources → destinations | Usage |
| --- | --- | --- | --- |
| TCP | `6443` | Agents → serveur | API et inscription des agents |
| UDP | `8472` | Tous les nœuds ↔ tous les nœuds | Réseau des pods avec Flannel VXLAN |
| TCP | `10250` | Tous les nœuds ↔ tous les nœuds | API du kubelet et collecte utilisée par metrics-server |

Le port UDP `8472` ne doit pas être exposé à Internet. Restreindre les sources
au réseau des nœuds et faire appliquer les règles par la personne responsable
du pare-feu. Ne pas ajouter de flux ouverts à toutes les adresses.

Les ports TCP `2379` et `2380` servent à etcd entre serveurs dans une
architecture HA : ils ne sont pas nécessaires pour le laboratoire à serveur
unique décrit ici. Un changement de CNI, de backend réseau, de CIDR ou de
composant peut modifier les flux requis ; vérifier la documentation K3s
correspondante avant tout changement.

Vérifier que chaque VM a un nom d'hôte distinct et que les agents peuvent
résoudre et joindre l'adresse stable du serveur sur le port `6443`. Utiliser
un nom DNS stable ou une adresse réservée ; le nom utilisé doit correspondre
au certificat présenté par l'API.

## 3. Choisir et épingler la version

Choisir une version K3s stable prise en charge par l'environnement et noter
sa valeur exacte, par exemple au format `vX.Y.Z+k3sN`. Cette valeur illustrative
**n'est pas une version à installer**. Les trois nœuds doivent utiliser la
même version pendant cette procédure.

Ne pas copier une version historique du POC sans vérifier ses correctifs,
sa disponibilité et la compatibilité avec les composants prévus. La version
retenue doit être consignée et revue lors des mises à jour.

## 4. Installer le serveur

Les commandes de cette section sont exécutées **sur la VM serveur** avec les
droits d'administration. Elles téléchargent le script officiel de K3s et
l'exécutent avec les privilèges du compte courant : traiter cette étape comme
une modification système sensible.

Télécharger le script depuis sa source officielle en conservant la validation
TLS, puis examiner le fichier avant de l'exécuter :

```bash
sudo curl --fail --show-error --location \
  https://get.k3s.io \
  --output /root/k3s-install.sh
sudo less /root/k3s-install.sh
```

Confirmer que le fichier provient bien de la source officielle et que la
version exacte a été choisie. Pour un environnement d'entreprise, suivre
également la méthode interne approuvée de vérification des artefacts et de
leur intégrité.

Créer une configuration minimale sur le serveur. Remplacer `k3s-server-1`
par un nom de nœud unique, stable et conforme à l'inventaire :

```bash
sudo install -d -m 700 /etc/rancher/k3s
sudo tee /etc/rancher/k3s/config.yaml >/dev/null <<'EOF'
node-name: k3s-server-1
secrets-encryption: true
EOF
sudo chmod 600 /etc/rancher/k3s/config.yaml
```

Ne placer aucun jeton dans un fichier versionné. `secrets-encryption: true`
active le chiffrement des Secrets Kubernetes dans le datastore K3s ; cela ne
remplace ni la protection de l'API et de ses accès, ni les sauvegardes.

Définir localement la version retenue à la place du marqueur, puis exécuter
l'installateur :

```bash
export INSTALL_K3S_VERSION='vX.Y.Z+k3sN'
sudo env INSTALL_K3S_VERSION="$INSTALL_K3S_VERSION" \
  sh /root/k3s-install.sh server
unset INSTALL_K3S_VERSION
```

**Ne pas exécuter cette commande avec le marqueur littéral.** Remplacer
`vX.Y.Z+k3sN` par la version exacte, validée et notée à l'étape précédente.
Ne pas fournir d'option qui installe la dernière version automatiquement.
Si le service ne démarre pas, arrêter et consulter les journaux avant de
recommencer.

Vérifier le service et l'état initial :

```bash
sudo systemctl is-active k3s
sudo systemctl status k3s --no-pager
sudo k3s kubectl get nodes -o wide
sudo k3s kubectl get pods -A
```

Le service doit être actif ; le serveur doit apparaître `Ready` après le
démarrage des composants système. Si des pods sont encore en démarrage,
attendre puis réexaminer leur état et les journaux. Ne pas poursuivre tant
que l'API et le serveur ne sont pas fonctionnels.

## 5. Protéger et transmettre le jeton d'agent

Le jeton K3s permet à un agent de rejoindre le cluster : le traiter comme un
secret administrateur. **Ne pas l'afficher dans un terminal partagé, une
capture, un ticket, une commande enregistrée dans l'historique ou Git.**

Sur le serveur, préparer une copie lisible uniquement par l'administrateur :

```bash
sudo install -o root -g root -m 600 \
  /var/lib/rancher/k3s/server/node-token \
  /root/k3s-agent-token
```

Transférer ce fichier aux agents au moyen d'un canal d'administration chiffré
et approuvé. Vérifier l'identité des hôtes SSH avant le transfert, installer
le fichier sur chaque agent sous `/etc/rancher/k3s/agent-token` avec le
propriétaire `root` et le mode `600`, puis supprimer toute copie temporaire
selon la procédure locale. Ne pas copier le contenu du jeton dans la
documentation ou un système non approuvé. Le jeton d'un agent est sensible ;
le révoquer ou le renouveler selon la procédure K3s si une exposition est
suspectée.

## 6. Rejoindre les agents

Effectuer les opérations suivantes **sur chaque VM agent**, l'une après
l'autre. Remplacer les exemples de nom et d'adresse par les valeurs validées.

Télécharger le même installateur officiel que celui utilisé pour le serveur,
le vérifier selon la procédure approuvée, puis créer une configuration
locale. Ne pas ajouter ce fichier ni le jeton à Git :

```bash
sudo curl --fail --show-error --location \
  https://get.k3s.io \
  --output /root/k3s-install.sh
sudo less /root/k3s-install.sh

sudo install -d -m 700 /etc/rancher/k3s
sudo tee /etc/rancher/k3s/config.yaml >/dev/null <<'EOF'
server: https://k3s-server.example.invalid:6443
token-file: /etc/rancher/k3s/agent-token
node-name: k3s-agent-1
EOF
sudo chmod 600 /etc/rancher/k3s/config.yaml
sudo chown root:root /etc/rancher/k3s/agent-token
sudo chmod 600 /etc/rancher/k3s/agent-token
```

`k3s-server.example.invalid` et `k3s-agent-1` sont des exemples : les remplacer
par le nom DNS réellement utilisé et un nom de nœud unique. Le fichier
`agent-token` doit déjà avoir été transféré de manière sécurisée avant
l'installation.

Installer exactement la même version épinglée :

```bash
export INSTALL_K3S_VERSION='vX.Y.Z+k3sN'
sudo env INSTALL_K3S_VERSION="$INSTALL_K3S_VERSION" \
  sh /root/k3s-install.sh agent
unset INSTALL_K3S_VERSION
```

Remplacer le marqueur par la version exacte avant exécution. Répéter sur le
second agent avec son propre nom de nœud. Attendre son inscription avant de
passer au suivant. Les valeurs d'exécution n'incluent pas le contenu du jeton ;
il reste stocké dans le fichier protégé par root.

## 7. Valider le cluster

Sur le serveur, vérifier les services et les nœuds attendus :

```bash
sudo systemctl is-active k3s
sudo k3s kubectl get nodes -o wide
sudo k3s kubectl get pods -A
```

Sur **chaque agent**, vérifier séparément son service local :

```bash
sudo systemctl is-active k3s-agent
```

Depuis le serveur, les trois nœuds doivent apparaître
avec des noms uniques et atteindre l'état `Ready`. Examiner les pods système :
ils doivent être sains ou avoir une raison connue et résolue pour leur état.

Conserver le kubeconfig généré par K3s sous `/etc/rancher/k3s/k3s.yaml` dans
un emplacement protégé. Il donne des droits d'administration au cluster ;
ne pas le publier, le committer, l'envoyer par messagerie ou le rendre lisible
par tous les utilisateurs. Si un poste d'administration doit l'utiliser,
transférer une copie par un canal approuvé, limiter ses permissions et
protéger sa sauvegarde.

En cas d'échec, consulter l'état détaillé et les journaux du nœud concerné :

```bash
sudo journalctl -u k3s --since "15 minutes ago" --no-pager
sudo journalctl -u k3s-agent --since "15 minutes ago" --no-pager
```

La seconde commande est à lancer sur un agent. Ne pas joindre de jetons,
kubeconfig, adresses internes ou journaux complets à un rapport public.

## 8. Limites, sauvegarde et opérations

- Cette architecture à serveur unique n'est pas hautement disponible.
- Une copie du kubeconfig n'est pas une sauvegarde du datastore, des volumes
  persistants ou des bases de données.
- La stratégie de sauvegarde K3s et les tests de restauration doivent
  correspondre au datastore réellement utilisé. Pour un serveur unique
  utilisant SQLite, ne pas supposer que les procédures de snapshot etcd
  s'appliquent.
- Avant une mise à jour, planifier une version prise en charge et compatible,
  sauvegarder selon la procédure approuvée, puis contrôler la restauration.
- Ne pas exécuter les scripts de désinstallation K3s pour « recommencer » :
  ils peuvent supprimer des données et des ressources. Toute désinstallation
  doit faire l'objet d'une procédure et d'une sauvegarde vérifiées.

## Contrôles avant de poursuivre

- [ ] Les trois nœuds sont des VM SLES 15 SP7 autorisées, avec des noms uniques.
- [ ] La version K3s est épinglée, identique sur chaque nœud et compatible.
- [ ] Les flux réseau sont approuvés et restreints ; le port VXLAN n'est pas
      exposé à Internet.
- [ ] Le serveur fonctionne et les deux agents apparaissent `Ready`.
- [ ] Le jeton et le kubeconfig sont protégés, absents de Git et non exposés.
- [ ] Les sauvegardes, leur stockage et un test de restauration sont prévus.
- [ ] Les limites du serveur unique sont acceptées pour l'environnement de test.

## Références officielles

- [Prérequis et flux réseau K3s](https://docs.k3s.io/installation/requirements)
- [Démarrage rapide et ajout d'agents](https://docs.k3s.io/quick-start)
- [Options et méthodes de configuration](https://docs.k3s.io/installation/configuration)
- [Haute disponibilité avec etcd embarqué](https://docs.k3s.io/datastore/ha-embedded)
