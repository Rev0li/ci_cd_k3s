# Identités et secrets

## Objectif

Comprendre comment les personnes et les outils s'identifient, comment leurs
droits sont définis et comment les secrets sont protégés dans une chaîne
CI/CD. Ce chapitre présente les principes généraux ; les installations et
les configurations détaillées viendront dans le parcours technique.

## Les notions essentielles

| Terme | Explication |
| --- | --- |
| **Identité** | Personne ou composant que l'on souhaite reconnaître : développeur, Jenkins ou application, par exemple. |
| **Authentification** | Vérification de l'identité : « qui êtes-vous ? » |
| **Autorisation** | Détermination des actions permises : « que pouvez-vous faire ? » |
| **Rôle ou groupe** | Moyen d'organiser des identités et leurs droits. Leur fonctionnement exact dépend de chaque outil. |
| **Secret** | Information sensible qui doit rester confidentielle, comme un mot de passe, un jeton ou une clé privée. |
| **Coffre de secrets** | Service qui permet de stocker, contrôler l'accès et, selon ses capacités, gérer le cycle de vie des secrets. |

Une connexion réussie ne signifie pas que toutes les opérations sont
autorisées. Un utilisateur peut, par exemple, se connecter à une interface
sans avoir le droit de modifier une configuration de production.

## Deux usages complémentaires

| Besoin | Exemple | Réponse possible |
| --- | --- | --- |
| Identifier un utilisateur | Une personne se connecte à une interface de déploiement. | Un fournisseur d'identité centralise l'authentification ; l'outil détermine ensuite les droits. |
| Fournir un secret à un composant | Une application doit accéder à sa base de données. | Le composant s'authentifie auprès d'un coffre et récupère le secret autorisé. |

**Keycloak** est un exemple de fournisseur d'identité. **Vault** est un
exemple de coffre de secrets. Ils répondent à des besoins différents et
peuvent être intégrés, mais leur utilisation ensemble n'est pas obligatoire.

## Authentifier et autoriser les personnes

Un fournisseur d'identité peut permettre à plusieurs outils de déléguer
l'authentification à un service commun. Cela peut offrir une connexion unique
(*Single Sign-On* ou **SSO**) et faciliter la gestion du départ d'un
utilisateur.

**OpenID Connect (OIDC)** est un protocole d'authentification couramment
utilisé pour relier un outil à un fournisseur d'identité. L'outil doit
toutefois prendre en charge le protocole et être configuré pour faire
confiance au fournisseur.

L'autorisation doit aussi être définie : un outil peut associer les groupes
ou rôles reçus à des permissions locales. Leur présence dans le fournisseur
d'identité ne suffit pas à donner automatiquement les bons droits dans chaque
outil.

```text
Personne -> outil -> fournisseur d'identité
                 <- identité et groupes, selon la configuration
Personne -> outil : actions autorisées selon les droits configurés
```

Il faut notamment prévoir l'attribution et le retrait des droits, la
séparation des responsabilités, ainsi qu'un accès de secours protégé et
testé en cas d'indisponibilité du fournisseur d'identité.

## Authentifier les composants

Jenkins, Argo CD et une application ont eux aussi besoin d'une identité pour
accéder aux services nécessaires. On parle souvent d'**identités techniques**
ou de **comptes de service**.

Chaque composant doit disposer uniquement des droits indispensables à sa
fonction. Par exemple, un outil qui lit un dépôt GitOps n'a pas
nécessairement besoin d'y écrire. Éviter les comptes humains partagés et les
identifiants administrateur pour les opérations courantes.

Les mécanismes disponibles dépendent des outils et de l'environnement : il
peut s'agir d'un jeton, d'un certificat ou d'une identité associée à un
composant. Vault propose notamment **AppRole** pour des services et une
authentification **Kubernetes** pour des applications exécutées dans un
cluster. Le choix, la transmission initiale des identifiants et leur
renouvellement doivent être étudiés pour chaque intégration.

## Gérer un secret avec un coffre

Exemple simplifié : une application a besoin d'un secret pour se connecter à
une base de données.

```text
1. Une identité et des droits limités sont définis pour l'application.
2. L'application, ou un composant autorisé agissant pour elle, s'authentifie.
3. Le coffre vérifie l'identité et les droits, puis fournit le secret autorisé.
4. L'application utilise ce secret pour accéder à sa base.
```

Le coffre ne supprime pas le besoin de protéger le secret lorsqu'il est
transmis et utilisé. Il faut également sécuriser les identifiants permettant
d'accéder au coffre : placer un mot de passe dans un coffre ne résout pas à
lui seul la question de l'authentification initiale.

Les détails varient selon le mode d'intégration : une application peut
consulter le coffre directement, recevoir un fichier ou utiliser un
mécanisme d'injection adapté à son environnement. Les secrets Kubernetes
peuvent faire partie de cette solution, mais ne sont pas un coffre complet à
eux seuls : leur protection dépend notamment des droits d'accès, du chiffrement
au repos et de la configuration du cluster.

## Préparer le cycle de vie

Pour chaque secret ou identité technique, déterminer :

1. **Le propriétaire et l'usage :** qui en est responsable et quel composant
   en a besoin.
2. **Les droits :** quelles ressources et opérations sont nécessaires, dans
   quel environnement, et qui approuve leur attribution.
3. **La distribution :** comment fournir l'accès initial et le secret au seul
   composant autorisé, sans les exposer dans Git ou les journaux.
4. **La durée de vie et le renouvellement :** quand et comment remplacer ou
   révoquer les identifiants, et comment l'application prend en compte une
   nouvelle valeur.
5. **La traçabilité et la reprise :** comment vérifier les accès, traiter une
   exposition et restaurer le service en cas d'incident.

Selon le service et la configuration, des identifiants temporaires ou générés
à la demande peuvent réduire la durée d'exposition. Ils ne remplacent pas
l'analyse des droits, le renouvellement ni la surveillance.

## Précautions à retenir

- Ne pas placer de secrets réels dans les dépôts Git, les exemples, les
  images de conteneur ou les journaux de pipeline.
- Limiter les droits et séparer les accès entre environnements et entre
  composants.
- Protéger les communications et vérifier l'identité des services grâce à
  une configuration TLS adaptée.
- Prévoir la révocation, la rotation, l'audit et la gestion d'une fuite.
  Retirer un secret d'un fichier ne l'efface pas nécessairement de
  l'historique Git : un secret exposé doit être révoqué ou remplacé.
- Protéger les sauvegardes du coffre et tester la restauration ainsi que les
  procédures de déverrouillage adaptées à l'environnement.

## Vérifications avant la mise en place

- [ ] Les utilisateurs, composants et responsables des accès sont identifiés.
- [ ] Les droits nécessaires sont définis pour chaque environnement, avec un
      processus d'attribution et de retrait.
- [ ] Les outils à relier au fournisseur d'identité et au coffre sont
      identifiés, ainsi que leurs mécanismes d'intégration possibles.
- [ ] Le stockage, la distribution initiale, le renouvellement et la révocation
      des secrets sont prévus.
- [ ] Les besoins de traçabilité, d'accès de secours, de sauvegarde et de
      restauration sont définis.
- [ ] Les intégrations et droits seront testés une fois les outils installés,
      y compris les refus d'accès attendus.

## À retenir

Keycloak peut aider à vérifier l'identité des utilisateurs ; Vault peut
centraliser des secrets et contrôler leur accès. Dans les deux cas, les
identités, les autorisations et les procédures de reprise restent à définir
et à vérifier pour chaque environnement.
