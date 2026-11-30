## Introduction

Dans la [partie 2](https://ericyawilhit.netlify.app/posts/nexgen-lab3-part2/), nous avons défini des périmètres et des stratégies pour contenir les privilèges d’administration. Ces mesures ont permis de corriger plusieurs faiblesses relevées lors de l’audit de la [partie 1](https://ericyawilhit.netlify.app/posts/nexgen-lab3-part1/). Notre environnement est-il pour autant entièrement sécurisé ?

Malgré la mise en place de plusieurs contrôles d’accès, des faiblesses importantes subsistent :

- Le modèle à niveaux protège les identités privilégiées, mais qu’en est-il des **comptes de service** ?
    
- Les stratégies de refus d’ouverture de session limitent les endroits où les comptes d’administration peuvent s’authentifier, mais qu’en est-il des **comptes d’administrateur locaux** ?
    
- La séparation des comptes d’administration limite l’impact d’une compromission, mais que se passe-t-il si les identifiants de ces comptes sont eux-mêmes volés ?
    
- Nos stratégies d’authentification doivent encore mieux protéger contre les **attaques par mot de passe et l’utilisation abusive de l’authentification**.
    

Autrement dit, nous avons défini des **périmètres pour l’accès d’administration**, mais nous n’avons pas encore suffisamment sécurisé les **identifiants et les mécanismes d’authentification** qui le sous-tendent.

Cette partie porte donc sur trois domaines complémentaires : **la protection des comptes de service, la gestion des identifiants locaux et le renforcement de l’authentification**.

Nous traiterons ces faiblesses au moyen des mesures suivantes :

- **gMSA**, pour supprimer la gestion manuelle des mots de passe des comptes de service ;
    
- **Windows LAPS**, pour gérer de façon centralisée les identifiants des administrateurs locaux ;
    
- des **stratégies de mot de passe, de verrouillage des comptes et Kerberos**, pour renforcer les règles d’authentification du domaine.

___

### Étape 1 : migrer le compte de service de l’application Web vers un gMSA

Notre compte de service utilise un mot de passe statique qui n’expire pas. Cela augmente le risque de compromission et expose le compte à des attaques telles que le **Kerberoasting**.

Pour corriger cette faiblesse, nous allons remplacer le compte utilisateur standard par un **compte de service géré de groupe** (**gMSA**). Ce choix s’explique par les avantages suivants :
- Le mot de passe du gMSA est géré par Active Directory, et non par un administrateur.
- Son mot de passe est long et généré aléatoirement, ce qui rend son cassage hors ligne beaucoup plus difficile.
- Le mot de passe n’est jamais utilisé ni saisi manuellement par une personne.
- Le mot de passe est renouvelé automatiquement, sans intervention humaine.

**Comment procéder ?** 
La migration nécessite plusieurs étapes :
- Le mot de passe du gMSA est généré et géré par le **Key Distribution Service (KDS)**, qui s’appuie sur une **clé racine KDS**. Une telle clé doit donc être disponible dans le domaine.
- Pour récupérer le mot de passe géré, `NXG-SRV-APP01` doit être autorisé à utiliser le gMSA. Plutôt que d’accorder directement ce droit au compte ordinateur, nous avons créé le groupe de sécurité dédié `GG-NXG-SRV-APP-gMSA-Hosts` et lui avons donné le droit de récupérer le mot de passe géré du gMSA.
- Après sa création, le gMSA doit être installé sur le serveur cible pour que celui-ci puisse utiliser le compte.
- Enfin, nous avons configuré le pool d’applications IIS pour qu’il utilise `gmsa-nxg-webapp$` comme identité.

### Vérification

![Pasted image 20260830112035](../../../Images/Pasted%20image%2020260830112035.png)

![Pasted image 20260830113245](../../../Images/Pasted%20image%2020260830113245.png)

![Pasted image 20260830093958](../../../Images/Pasted%20image%2020260830093958.png)

![Pasted image 20260830095013](../../../Images/Pasted%20image%2020260830095013.png)

Nous avons vérifié que :

- Le gMSA a bien été créé avec la classe `msDS-GroupManagedServiceAccount`.
- `NXG-SRV-APP01` est autorisé à récupérer son mot de passe géré.
- Le gMSA a bien été installé sur `NXG-SRV-APP01`.
- `Test-ADServiceAccount` a renvoyé `True`.
- Le pool d’applications IIS utilise `NEXGEN\gmsa-nxg-webapp$`.
- Les SPN HTTP sont associés au gMSA et ne sont plus détenus par l’ancien compte de service.

À l’issue de la migration, la gestion du mot de passe n’incombe plus aux personnes : elle est confiée à Active Directory. Cela réduit sensiblement les risques liés aux identifiants statiques des comptes de service et l’exposition au Kerberoasting relevée lors de l’audit initial.

___

## Étape 2 : protéger les identifiants des administrateurs locaux avec Windows LAPS

Dans notre architecture, le **modèle à niveaux** protège les comptes de domaine à privilèges élevés. D’autres comptes privilégiés doivent toutefois être pris en compte : les **comptes d’administrateur locaux**.

Ces comptes disposent de tous les privilèges d’administration sur leurs machines respectives, mais leurs identifiants ne sont pas encore gérés de façon centralisée. Quelqu’un doit décider :

- Quel mot de passe attribuer à chaque compte ?
    
- Où le conserver ?
    
- Quand le renouveler ?
    
- Qui peut le récupérer ?
    
- Comment savoir qui l’a récupéré ?
    

Toutes ces opérations doivent être effectuées manuellement.

La solution consiste à mettre en place **Local Administrator Password Solution (LAPS)**.

**LAPS** est une fonctionnalité Windows qui automatise le cycle de vie du mot de passe de l’administrateur local :

- L’ordinateur génère un nouveau mot de passe.
    
- LAPS stocke le mot de passe dans Active Directory.
    
- Le mot de passe du compte Administrateur local est modifié.
    
- Le mot de passe atteint sa date d’expiration.
    
- LAPS en génère un nouveau.
    
- Le cycle recommence.
    

LAPS permet de définir des stratégies qui encadrent le cycle de vie du mot de passe, notamment :

- La longueur et la complexité du mot de passe généré.
    
- La fréquence de renouvellement du mot de passe.
    
- Les personnes autorisées à récupérer le mot de passe enregistré pour le compte administrateur local d’un ordinateur donné.
    

La gestion manuelle des mots de passe est ainsi supprimée et remplacée par un processus centralisé, contrôlé et auditable pour les identifiants locaux à privilèges.

### 1. Mettre en place Windows LAPS

Windows LAPS propose deux modes de gestion des comptes :

- **Gestion manuelle du compte :** l’administrateur informatique crée et configure le compte local cible. Windows LAPS ne gère que son mot de passe.
    
- **Gestion automatique du compte :** Windows LAPS gère tout le cycle de vie du compte cible. Il peut créer un compte personnalisé, configurer ses propriétés, l’ajouter au groupe Administrateurs local, l’activer ou le désactiver et renouveler son mot de passe automatiquement.
    

Pour ce lab, nous utiliserons la **gestion automatique des comptes** avec un compte administrateur local personnalisé. Le compte intégré Administrator restera ainsi inutilisé et désactivé, tandis qu’un compte distinct, géré par LAPS, sera disponible pour les accès d’urgence ou d’administration.

#### 1.1 Préparer Active Directory

Avant de configurer Windows LAPS, nous devons étendre le schéma Active Directory avec les attributs nécessaires à l’enregistrement des informations du compte géré par LAPS.

```powershell
Import-Module LAPS

Update-LapsADSchema
```

La mise à jour du schéma ne doit être effectuée qu’une seule fois pour le domaine.

Nous devons ensuite déléguer les permissions nécessaires.

Windows LAPS nécessite deux types de permissions :

1. **Permission d’écriture propre à l’ordinateur** — autorise les ordinateurs à mettre à jour leurs propres informations LAPS dans Active Directory.
    
2. **Permission de récupération du mot de passe** — définit quels administrateurs peuvent récupérer les mots de passe enregistrés.
    

Nous autorisons d’abord les ordinateurs des OU de niveau 1 et de niveau 2 à mettre à jour leurs propres attributs LAPS :

```powershell
Set-LapsADComputerSelfPermission `
    -Identity "OU=Computers,OU=NexGen-Tier1,DC=nexgen,DC=lab"

Set-LapsADComputerSelfPermission `
    -Identity "OU=Computers,OU=NexGen-Tier2,DC=nexgen,DC=lab"
```

Cette configuration sépare les droits **d’écriture** des informations LAPS et les droits **de lecture** des mots de passe LAPS.

#### 1.2 Contrôler la récupération des mots de passe LAPS

Le renouvellement des mots de passe ne suffit pas. Nous devons également contrôler qui peut récupérer les identifiants stockés dans Active Directory.

Plutôt que d’accorder les droits de lecture du mot de passe directement à chaque administrateur, nous utiliserons des groupes de sécurité dédiés :

```text
GG-NXG-T1-LAPS-Readers
GG-NXG-T2-LAPS-Readers
```

Ces groupes contiendront les groupes d’administration autorisés à récupérer les mots de passe LAPS de leur niveau respectif.

```powershell
New-ADGroup `
    -Name "GG-NXG-T1-LAPS-Readers" `
    -SamAccountName "GG-NXG-T1-LAPS-Readers" `
    -GroupCategory Security `
    -GroupScope Global `
    -Path "OU=Admin-Groups,OU=NexGen-Tier1,DC=nexgen,DC=lab"

Add-ADGroupMember `
    -Identity "GG-NXG-T1-LAPS-Readers" `
    -Members "GG-T1-Admins"
```

Et pour le niveau 2 :

```powershell
New-ADGroup `
    -Name "GG-NXG-T2-LAPS-Readers" `
    -SamAccountName "GG-NXG-T2-LAPS-Readers" `
    -GroupCategory Security `
    -GroupScope Global `
    -Path "OU=Admin-Groups,OU=NexGen-Tier2,DC=nexgen,DC=lab"

Add-ADGroupMember `
    -Identity "GG-NXG-T2-LAPS-Readers" `
    -Members "GG-T2-Admins"
```

Nous pouvons alors déléguer le droit de récupérer les mots de passe LAPS :

```powershell
Set-LapsADReadPasswordPermission `
    -Identity "OU=NexGen-Tier1,DC=nexgen,DC=lab" `
    -AllowedPrincipals @("NEXGEN\GG-NXG-T1-LAPS-Readers")

Set-LapsADReadPasswordPermission `
    -Identity "OU=NexGen-Tier2,DC=nexgen,DC=lab" `
    -AllowedPrincipals @("NEXGEN\GG-NXG-T2-LAPS-Readers")
```

La récupération des mots de passe est ainsi contrôlée indépendamment de l’administration des serveurs.

Par exemple, un administrateur de niveau 1 peut administrer un serveur de ce niveau sans obtenir automatiquement le droit de récupérer tous les mots de passe gérés par LAPS. Seuls les membres du groupe dédié de lecteurs LAPS reçoivent ce droit.

#### 1.3 Configurer les stratégies LAPS

Les stratégies LAPS seront appliquées aux ordinateurs des **niveaux 1 et 2**.

Nous allons donc créer deux GPO :

```text
Tier1-LAPS
Tier2-LAPS
```

![Pasted image 20260830193629](../../../Images/Pasted%20image%2020260830193629.png)

Ces stratégies configurent le client Windows LAPS sur les ordinateurs de leur niveau respectif.

Nous configurerons notamment Windows LAPS pour :

- utiliser la **gestion automatique des comptes** ;
    
- créer un compte administrateur local personnalisé et dédié ;
    
- ajouter ce compte au groupe Administrateurs local ;
    
- générer un mot de passe aléatoire robuste ;
    
- renouveler automatiquement le mot de passe ;
    
- sauvegarder le mot de passe dans Active Directory ;
    
- contrôler l’état d’activation du compte selon nos exigences de sécurité.
    
![Pasted image 20260830192854](../../../Images/Pasted%20image%2020260830192854.png)

Le cycle de vie du mot de passe du compte administrateur local ne dépend donc plus des administrateurs humains.

#### 1.4 Désactiver le compte Administrator intégré

Windows LAPS peut gérer le compte Administrator intégré, mais nous avons choisi d’utiliser un **compte personnalisé distinct**.

Le compte Administrator intégré est donc désactivé au moyen d’une GPO distincte :

```text
Disabling Built-in Admin Account
```

Cette GPO est liée aux OU d’ordinateurs des niveaux 1 et 2.

La stratégie concernée est la suivante :

```text
Computer Configuration
    └── Policies
        └── Windows Settings
            └── Security Settings
                └── Local Policies
                    └── Security Options
                        └── Accounts:
                            Administrator account status
```

Nous définissons cette stratégie sur :

> **Disabled**

Ces deux mesures sont clairement séparées :

```text
Windows LAPS
    │
    ├── Crée un administrateur local personnalisé
    ├── Génère le mot de passe
    ├── Renouvelle le mot de passe
    └── Stocke le mot de passe dans AD

GPO de renforcement des comptes locaux
    │
    └── Désactive Administrator intégré
```

Après l’application de la stratégie, nous pouvons vérifier l’état effectif sur `NXG-SRV-APP01` :

```powershell
Get-LocalUser -Name "Administrator" |
    Select-Object Name, Enabled, PasswordLastSet
```

Le résultat attendu est le suivant :

```text
Name            Enabled
----            -------
Administrator   False
```

Nous pouvons également vérifier que la GPO correspondante a bien été appliquée :

```powershell
gpresult /r /scope computer
```

![Pasted image 20260901122220](../../../Images/Pasted%20image%2020260901122220.png)

À ce stade, le compte Administrator intégré est désactivé, tandis que le compte administrateur dédié et géré par LAPS reste disponible conformément à la stratégie configurée.

### 2.5 Vérifier la récupération du mot de passe

Enfin, nous devons vérifier que LAPS gère bien le compte et que notre **modèle d’autorisation** fonctionne comme prévu.

Depuis un compte autorisé d’administrateur de niveau 1, nous pouvons récupérer le mot de passe d’un ordinateur de ce niveau :

```powershell
Get-LapsADPassword -Identity "NXG-SRV-APP01" -AsPlainText
```

![Pasted image 20260830224241](../../../Images/Pasted%20image%2020260830224241.png)

Il est essentiel de comprendre que le mot de passe n’est pas simplement « disponible dans Active Directory ». L’accès est contrôlé par les permissions que nous avons déléguées précédemment.

Notre modèle final est donc le suivant :

```text
                    Active Directory
                           │
              ┌────────────┴────────────┐
              │                         │
       Ordinateurs de niveau 1          Ordinateurs de niveau 2
              │                         │
              ▼                         ▼
        Windows LAPS              Windows LAPS
              │                         │
              ▼                         ▼
     Administrateur local dédié       Administrateur local dédié
              │                         │
              └────────────┬────────────┘
                           │
                    Mot de passe LAPS
                           │
                  ┌────────┴────────┐
                  │                 │
           Lecteurs LAPS N1   Lecteurs LAPS N2
```

Cette mise en œuvre traite deux risques liés aux identifiants locaux : la **gestion manuelle des mots de passe d’administrateur local** et l’utilisation persistante du **compte Administrator intégré bien connu**.

___

## Étape 3 : renforcer les stratégies d’authentification

Après avoir sécurisé les comptes de service et les identifiants des administrateurs locaux, nous renforçons les mécanismes d’authentification utilisés par les utilisateurs du domaine.

Pour cette étape, nous allons configurer trois stratégies à l’échelle du domaine :

- **Stratégie de mot de passe**
    
- **Stratégie de verrouillage des comptes**
    
- **Stratégie Kerberos**
    

Ces stratégies seront configurées dans la **stratégie de domaine par défaut (Default Domain Policy)**, car elles définissent les exigences d’authentification pour tout le domaine NexGen.

---

#### 3.1 Stratégie de mot de passe

La première mesure concerne la stratégie de mot de passe. À elle seule, la robustesse d’un mot de passe ne protège pas complètement contre les attaques visant les identifiants, mais elle reste une protection importante pour les comptes gérés par des personnes.

Nous avons configuré les paramètres suivants :

|Stratégie|Configuration|
|---|--:|
|Conserver l’historique des mots de passe|**24 mots de passe**|
|Durée de validité maximale du mot de passe|**42 jours**|
|Durée de validité minimale du mot de passe|**1 jour**|
|Longueur minimale du mot de passe|**14 caractères**|
|Le mot de passe doit respecter les exigences de complexité|**Activé**|
|Stocker les mots de passe avec un chiffrement réversible|**Désactivé**|

La longueur, la complexité et l’historique rendent plus difficiles la devinette et la réutilisation des mots de passe. La durée de validité maximale limite le temps pendant lequel un mot de passe compromis peut rester valide.

Après avoir configuré la stratégie, nous avons forcé une mise à jour des stratégies de groupe :

```powershell
gpupdate /force
```

Nous avons ensuite vérifié la stratégie de mot de passe effective du domaine :

```powershell
net accounts
```

La configuration obtenue confirme que la stratégie de mot de passe a bien été appliquée :

```text
Minimum password age (days):                          1
Maximum password age (days):                          42
Minimum password length:                              14
Length of password history maintained:                24
```

---

#### 3.2 Stratégie de verrouillage des comptes

Une stratégie de mot de passe robuste n’empêche pas un attaquant de tenter à répétition de s’authentifier sur un compte.

Pour limiter les attaques par force brute et par pulvérisation de mots de passe, nous avons configuré la **stratégie de verrouillage des comptes**.

Nous avons retenu les valeurs suivantes :

|Stratégie|Configuration|
|---|--:|
|Seuil de verrouillage du compte|**5 tentatives incorrectes**|
|Durée de verrouillage du compte|**15 minutes**|
|Réinitialiser le compteur après|**15 minutes**|

Après cinq tentatives d’authentification incorrectes consécutives, le compte est donc temporairement verrouillé pendant 15 minutes.

La fenêtre d’observation est également de 15 minutes : si le seuil de verrouillage n’est pas atteint, le compteur d’échecs est réinitialisé au bout de ce délai.

Cette stratégie protège contre les tentatives d’authentification répétées tout en évitant des périodes de verrouillage excessivement longues.

Le verrouillage des comptes doit toutefois être configuré avec soin. Un attaquant pourrait provoquer intentionnellement le verrouillage des comptes d’utilisateurs légitimes et transformer cette mesure en vecteur de déni de service. Les valeurs doivent donc être adaptées aux exigences opérationnelles et de sécurité de l’organisation.

Après avoir appliqué la stratégie :

```powershell
gpupdate /force
```

nous avons vérifié la configuration effective :

```powershell
net accounts
```

Le résultat confirme les valeurs suivantes :

```text
Lockout threshold:                                    5
Lockout duration (minutes):                           15
Lockout observation window (minutes):                15
```

---

#### 3.3 Stratégie Kerberos

Le dernier volet du renforcement de l’authentification est la **stratégie Kerberos**.

Kerberos est le principal protocole d’authentification utilisé par Active Directory. Notre configuration utilise déjà un chiffrement Kerberos moderne tel qu’AES-256, mais la sécurité dépend également de la durée de validité des tickets et de la manière dont le KDC applique les restrictions d’authentification.

Nous avons configuré les paramètres suivants :

|Stratégie Kerberos|Configuration|
|---|--:|
|Appliquer les restrictions d’ouverture de session utilisateur|**Activé**|
|Durée de vie maximale d’un ticket de service|**600 minutes**|
|Durée de vie maximale d’un ticket utilisateur|**10 heures**|
|Durée maximale de renouvellement d’un ticket utilisateur|**7 jours**|
|Tolérance maximale de synchronisation de l’horloge des ordinateurs|**5 minutes**|

Ces paramètres contrôlent la durée de vie des tickets d’authentification Kerberos et la période pendant laquelle ils peuvent être renouvelés.

Par exemple, le parcours d’authentification d’un utilisateur peut être représenté ainsi :

```text
User
  │
  │ Authentification
  ▼
KDC
  │
  ├── TGT
  │     └── Valid for up to 10 hours
  │
  └── Service Ticket
        └── Valid for up to 600 minutes
```

La limitation de la durée de vie des tickets réduit la période pendant laquelle un ticket volé pourrait être utilisé de façon abusive.

La tolérance de cinq minutes est également importante, car Kerberos s’appuie sur des horodatages pour se protéger contre les attaques par rejeu. Les membres du domaine doivent donc synchroniser précisément leur horloge avec le domaine.

Après avoir configuré la stratégie, nous avons appliqué la mise à jour des stratégies de groupe :

```powershell
gpupdate /force
```

Nous avons ensuite utilisé `klist` pour examiner les tickets Kerberos émis au compte de test et confirmer que le domaine émettait des tickets utilisant **AES-256-CTS-HMAC-SHA1-96**.

---

### Résultat

Avec ces trois stratégies, NexGen dispose désormais d’un socle d’authentification applicable à tout le domaine et couvrant trois domaines complémentaires :

```text
                 Renforcement de l’authentification
                              │
        ┌─────────────────────┼─────────────────────┐
        │                     │                     │
        ▼                     ▼                     ▼
  Mots de passe         Verrouillage des         Stratégie
                          comptes                Kerberos
        │                     │                     │
        ▼                     ▼                     ▼
 Robustesse et         Protection contre       Durée de vie
 cycle de vie          force brute et          des tickets et
                         pulvérisation         règles d’accès
```

Ces mesures ne remplacent pas les protections des identités mises en place précédemment. Elles ajoutent une couche de sécurité supplémentaire au processus d’authentification lui-même.

Associées à la **segmentation d’AD en niveaux, aux restrictions d’ouverture de session d’administration, à LAPS et aux gMSA**, elles contribuent à une approche de défense en profondeur pour la sécurité d’Active Directory.

___

## Conclusion

Ce lab est parti d’une question simple : **comment renforcer la sécurité d’un environnement Active Directory du point de vue de la gestion des identités et des accès (IAM) ?**

Au lieu de nous concentrer sur des paramètres de sécurité isolés, nous avons commencé par repérer les faiblesses dans la gestion des identités et des privilèges.

Le premier problème majeur concernait les **accès privilégiés**. Dans l’environnement initial, les privilèges d’administration n’étaient pas suffisamment séparés, ce qui permettait à un compte compromis de se déplacer latéralement dans l’infrastructure. Nous avons corrigé cette faiblesse en mettant en place un **modèle Active Directory à niveaux**, qui sépare les comptes et systèmes d’administration selon leur niveau de sécurité et limite les emplacements où chaque identité peut s’authentifier.

La séparation des privilèges ne suffisait toutefois pas. Nous avons ensuite identifié d’autres types d’identités privilégiées qui n’étaient pas couverts par le modèle à niveaux.

Pour les **comptes de service**, nous avons migré le compte statique de l’application Web vers un **compte de service géré de groupe (gMSA)**. La gestion du mot de passe a ainsi été transférée des administrateurs vers Active Directory, qui génère et renouvelle automatiquement le mot de passe. Cela réduit nettement les risques associés aux identifiants de comptes de service de longue durée.

Nous nous sommes ensuite occupés des **comptes d’administrateur locaux**. Même si le modèle à niveaux protégeait les comptes d’administration du domaine, les administrateurs locaux conservaient des privilèges importants sur chaque machine. **Windows LAPS** a permis de gérer ces identifiants de façon centralisée et automatisée : génération, renouvellement, stockage et récupération contrôlée des mots de passe. Nous avons également désactivé le compte Administrator intégré et créé un compte dédié géré par LAPS.

Enfin, nous avons renforcé la **couche d’authentification** du domaine grâce aux stratégies de mot de passe, de verrouillage des comptes et Kerberos. Ces mesures ne constituent pas une protection principale contre toutes les attaques visant les identifiants, mais ajoutent une défense contre la devinette de mots de passe, les attaques par force brute et les durées de vie excessives des tickets Kerberos.

Le modèle de sécurité obtenu peut se résumer ainsi :

```text
                       Active Directory
                              │
       ┌──────────────────────┼──────────────────────┐
       │                      │                      │
       ▼                      ▼                      ▼
 Contrôle des accès      Gestion des           Renforcement de
 privilégiés             identifiants          l’authentification
       │                      │                      │
       ▼                      ▼                      ▼
 Modèle à niveaux       gMSA et LAPS          Mots de passe
 Refus d’ouverture     Compte local dédié     Verrouillage
 de session                                   Kerberos
```

Surtout, chaque mesure traite une partie différente de la surface d’attaque liée aux identités :

|Problème de sécurité|Mesure mise en place|
|---|---|
|Privilèges d’administration excessifs|**Modèle à niveaux**|
|Déplacements latéraux par des comptes d’administration|**Stratégies de refus d’ouverture de session**|
|Mots de passe statiques des comptes de service|**gMSA**|
|Identifiants partagés des administrateurs locaux|**Windows LAPS**|
|Compte Administrator intégré et bien connu|**GPO de renforcement des comptes**|
|Deviner les mots de passe et attaques par force brute|**Stratégie de verrouillage des comptes**|
|Gestion insuffisante des mots de passe|**Stratégie de mot de passe**|
|Durée de vie excessive des tickets Kerberos|**Stratégie Kerberos**|

L’une des principales leçons de ce lab est que **la sécurité d’Active Directory ne s’obtient pas en déployant une seule technologie ou en activant une liste de paramètres recommandés**.

Les mesures de sécurité doivent répondre à des risques réels.

Par exemple, ajouter une PKI simplement parce qu’elle est courante en entreprise n’améliorerait pas nécessairement cette architecture. Sans besoin concret d’authentification par certificat, de TLS interne, de cartes à puce ou d’un autre cas d’usage dépendant d’une PKI, son introduction ajouterait de la complexité opérationnelle sans corriger de faiblesse identifiée.

C’est aussi pourquoi la mise en œuvre ne s’est pas arrêtée à la configuration des stratégies. Nous avons vérifié leur fonctionnement : contrôle des stratégies de groupe effectives, validation des tickets Kerberos, test des permissions de récupération des mots de passe LAPS, vérification du gMSA et confirmation du comportement attendu des périmètres d’administration.

L’environnement obtenu n’est **pas invulnérable**. En production, plusieurs sujets resteraient à examiner, comme la supervision et la détection, la sécurité des postes d’administration, les chemins de délégation, AD CS si un cas d’usage concret se présente, la sécurité des sauvegardes, le renforcement des contrôleurs de domaine et la protection contre le vol d’identifiants.

L’objectif de ce lab n’était toutefois pas de créer un environnement Active Directory « inviolable ».

Il s’agissait de transformer un environnement d’identités initialement permissif en un environnement où **les privilèges sont séparés, les identifiants sont gérés, l’authentification est renforcée et les accès d’administration sont contrôlés délibérément**.

C’est le fondement d’une architecture de **gestion des identités et des accès (IAM)** plus mature.





