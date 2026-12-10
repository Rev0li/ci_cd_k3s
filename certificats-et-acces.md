# Certificats et sécurisation des accès

## Objectif

Comprendre comment protéger les échanges entre utilisateurs et services,
quel rôle jouent les certificats et comment cert-manager peut aider à les
gérer dans Kubernetes.

Ce chapitre présente les principes généraux. Les configurations détaillées,
les commandes et les choix propres à un environnement seront abordés dans
les parcours techniques.

## Protéger les échanges et contrôler les droits

Deux besoins complémentaires doivent être traités :

- **Protéger la communication** entre un client et un service et permettre
  au client de vérifier qu'il parle au service attendu.
- **Contrôler les accès** pour déterminer quelles personnes ou quels
  composants peuvent utiliser ce service et quelles opérations ils peuvent
  effectuer.

Un certificat valide ne donne pas automatiquement à son détenteur le droit
d'effectuer une opération. Inversement, des identifiants corrects ne
garantissent pas que la connexion au service est protégée. Les principes
d'identité, d'authentification et d'autorisation sont présentés dans le
chapitre [Identités et secrets](identites-et-secrets.md).

## HTTPS et TLS

**TLS** est un protocole qui protège les échanges entre un client et un
service. **HTTPS** utilise TLS pour sécuriser les communications HTTP.

Lors d'une connexion HTTPS correctement configurée, le client vérifie
notamment que le certificat présenté :

1. correspond au nom ou à l'adresse utilisés pour joindre le service ;
2. est dans sa période de validité ;
3. est relié à une autorité de certification à laquelle il fait confiance.

Ces vérifications participent à l'authentification du service et à la
protection des échanges contre l'écoute et la modification en transit.
Elles ne dispensent pas de configurer les droits ni de sécuriser le service
lui-même.

## Certificats, clés et autorités

Un **certificat** associe des informations d'identité, comme des noms de
services, à une clé publique. La **clé privée** associée permet au service
de prouver qu'il possède cette identité : elle doit rester confidentielle.
Le certificat public, lui, peut être distribué aux clients lorsque nécessaire.

Une **autorité de certification**, ou **CA**, émet des certificats selon des
règles définies. Une chaîne de confiance peut comprendre une autorité racine,
une ou plusieurs autorités intermédiaires et le certificat du service.

Une autorité peut être publique ou interne. Une CA interne doit être
explicitement reconnue par les clients concernés ; un certificat n'est pas
considéré fiable simplement parce qu'il existe. Les noms figurant dans le
certificat doivent aussi correspondre aux noms ou adresses réellement utilisés.

Il faut protéger les clés privées de la CA et des services, limiter les
personnes et composants autorisés à demander des certificats et définir les
noms qu'ils peuvent obtenir.

## Le cycle de vie d'un certificat

Un certificat n'est pas permanent. Son cycle de vie comprend notamment :

1. **Demande et émission :** un certificat est demandé à une autorité
   autorisée, pour des noms et une durée définis.
2. **Distribution :** le certificat et sa clé privée sont fournis au service ;
   les clients doivent disposer de la chaîne de confiance nécessaire.
3. **Renouvellement :** un nouveau certificat est obtenu et pris en compte
   avant l'expiration de l'ancien.
4. **Révocation et remplacement :** en cas de compromission ou de changement
   de besoin, appliquer la procédure adaptée à l'autorité et aux clients.

Le renouvellement doit être surveillé et testé : une automatisation mal
configurée ou une autorité indisponible peut entraîner une expiration.
Selon les clients et leur configuration, la vérification de révocation n'est
pas nécessairement effectuée : il faut vérifier le fonctionnement réel des
mécanismes retenus.

## Le rôle de cert-manager et de Vault PKI

Dans Kubernetes, **cert-manager** aide à obtenir et renouveler des certificats
auprès d'autorités configurées. Il observe des ressources Kubernetes qui
expriment les certificats souhaités et utilise un émetteur configuré pour
faire les demandes.

**Vault PKI** est un exemple de service pouvant émettre des certificats.
cert-manager peut être configuré pour lui demander des certificats, sous
réserve que les accès, la confiance et les règles d'émission soient définis.
D'autres types d'autorités peuvent également être utilisés.

```text
Configuration du certificat dans Kubernetes
                    |
                    v
               cert-manager
                    |
                    | demande autorisée
                    v
       Autorité de certification configurée
                    |
                    v
    Certificat et clé mis à disposition du service
                    |
                    v
         Client connecté en HTTPS
```

Le schéma est simplifié : les mécanismes exacts de génération, de stockage et
de distribution de la clé dépendent de la configuration. Les Secrets
Kubernetes éventuellement utilisés doivent être protégés par des droits et
un chiffrement adaptés. Leur présence ne constitue pas à elle seule une
protection complète.

## Où protéger les connexions ?

Identifier les flux avant de choisir la configuration : navigateur vers
interface, Jenkins vers Git et le registre, Argo CD vers Git et l'API
Kubernetes, ou encore application vers base de données.

Dans Kubernetes, un contrôleur Ingress peut terminer TLS pour l'accès externe.
Cela ne protège pas automatiquement les communications entre ce contrôleur
et l'application, ni les autres flux internes : chaque liaison doit être
évaluée selon les risques et les possibilités des composants.

Les certificats ne remplacent pas la restriction des accès réseau ni les
autorisations. Éviter de désactiver la vérification TLS pour contourner un
problème de certificat ; corriger plutôt les noms, la chaîne de confiance
ou la configuration concernée.

## Vérifications avant la mise en place

- [ ] Les services exposés, leurs noms DNS et leurs clients sont identifiés.
- [ ] Les flux à protéger et les responsabilités de chaque composant sont définis.
- [ ] L'autorité de certification et la façon de distribuer sa confiance sont choisies.
- [ ] Les droits de demande, les noms autorisés et la protection des clés sont définis.
- [ ] La durée de validité, le renouvellement, la surveillance et la procédure
      de remplacement sont prévus.
- [ ] Les accès aux outils, aux Secrets Kubernetes et aux configurations sont
      limités aux besoins identifiés.
- [ ] Les connexions, les refus attendus et le renouvellement seront testés
      après installation.

## À retenir

TLS protège les échanges lorsqu'il est correctement configuré et vérifié.
Une autorité de certification établit la confiance dans les certificats ;
cert-manager peut aider à les gérer dans Kubernetes. Ces mécanismes
complètent la gestion des identités et des droits, sans la remplacer.
