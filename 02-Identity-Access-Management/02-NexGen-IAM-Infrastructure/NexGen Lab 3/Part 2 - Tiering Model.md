## Introduction
Dans la [partie 1 – Audit d’urgence](Part%201%20-%20Emergency%20Audit.md), nous avons audité le domaine et relevé plusieurs vulnérabilités critiques : des identifiants de Domain Admin présents sur un poste standard, des comptes de service qui ne sont pas des gMSA, une structure d’OU plate et des hôtes placés dans le conteneur `Computers` par défaut.

Dans ce lab, nous allons corriger ces vulnérabilités en mettant en œuvre l’Enterprise Access Model de Microsoft. L’objectif est de séparer les privilèges, les systèmes et les identifiants d’administration dans des périmètres de sécurité distincts, définis selon le risque et la criticité. Le principe central est simple : **ne jamais exposer les identifiants d’un compte fortement privilégié sur un ordinateur standard ou moins critique**. Ainsi, si un poste standard est compromis, un attaquant ne pourra pas extraire de la mémoire des identifiants à privilèges élevés.

La mise en œuvre suit quatre étapes principales :

---

## Étape 1 : restructuration des OU
Du point de vue de la sécurité, le rôle principal d’une unité d’organisation (OU) n’est pas de reproduire l’organigramme de l’entreprise, mais de représenter des périmètres de sécurité. Le regroupement d’objets de même criticité dans des OU dédiées permet d’appliquer des objets de stratégie de groupe (GPO) et des règles de délégation adaptés. 

Voici la structure que nous allons mettre en place :

```text
DC=nexgen,DC=lab
├── OU=NexGen-Tier0
│   ├── OU=Admin-Accounts
│   ├── OU=Admin-Groups
│   ├── OU=Service-Accounts
│   └── OU=Computers (Domain Controllers)
├── OU=NexGen-Tier1
│   ├── OU=Admin-Accounts
│   ├── OU=Admin-Groups
│   ├── OU=Service-Accounts
│   └── OU=Computers (NXG-SRV-APP01)
└── OU=NexGen-Tier2
    ├── OU=Admin-Accounts
    ├── OU=Admin-Groups
    ├── OU=Computers (NXG-WKS-FIN01, NXG-ADM-IT01)
    └── OU=Standard-Users
        └── OU=NexGen-Infrastructures
            ├── OU=IT
            │   ├── OU=Users
            │   ├── OU=Groups
            └── ... (HR, Finance, R&D, Sales)

```

### Règles d’administration

* **Séparation des niveaux :** chaque niveau dispose de comptes d’administration dédiés, utilisés uniquement pour gérer son périmètre.
* **Séparation des comptes :** les administrateurs utilisent des comptes distincts : un compte standard pour les tâches quotidiennes (courriel, navigation Web, par exemple) et un compte d’administration dédié pour chaque niveau qu’ils gèrent.
* **Classement des utilisateurs :** tous les comptes utilisateurs standards sont placés sous `Standard-Users`, avec une organisation par service. Dans chaque service, les objets sont classés par type : comptes utilisateurs dans `Users` et groupes de sécurité dans `Groups`.

Le script de cette étape se trouve dans [[../Ressources/Scripts/Phase2-Step1.ps1|Phase2-Step1]].

---

## Étape 2 : séparation des privilèges et délégation

Une vulnérabilité majeure des installations Active Directory par défaut réside dans la dépendance à un compte unique disposant de tous les privilèges, comme `Domain Admin` ou le compte intégré `Administrator`. Ces comptes étant fortement ciblés, leur compromission peut entraîner la prise de contrôle complète du domaine.

Pour réduire la surface d’attaque, nous limitons l’usage quotidien des comptes Domain Admin au moyen de trois mesures :

1. **Créer des comptes dédiés à chaque niveau :** provisionner des comptes d’administration distincts pour chaque niveau (par exemple, `adm-user-t0`, `adm-user-t1`, `adm-user-t2`).
2. **Créer des groupes de sécurité par niveau :** mettre en place des groupes d’administration (`GG-T0-Admins`, `GG-T1-Admins` et `GG-T2-Admins`).
3. **Déléguer les permissions d’administration :** attribuer des droits précis directement aux groupes de niveau, sans les ajouter à des groupes intégrés à privilèges élevés comme `Domain Admins` ou `Enterprise Admins`, conformément au principe du moindre privilège (PoLP).

### Répartition des délégations de permissions

* **Niveau 0 (identité et plan de contrôle) :** les administrateurs de niveau 0 gèrent les contrôleurs de domaine, la PKI et les fournisseurs d’identité. Comme ces composants contrôlent les identités dans l’ensemble du domaine, ces administrateurs ont le contrôle total des objets du domaine et appartiennent au groupe `Domain Admins`.
* **Niveau 1 (serveurs et applications) :** les administrateurs de serveurs doivent pouvoir déployer des bases de données, des applications Web (Gitea ou Nextcloud, par exemple) et des serveurs métier sans disposer d’une autorité sur tout le domaine. Leurs droits se limitent à créer et gérer les objets ordinateur dans `OU=NexGen-Tier1`, à gérer les comptes de service gérés de groupe (gMSA) et à contrôler les groupes d’administrateurs locaux du niveau 1.
* **Niveau 2 (postes et assistance) :** le personnel d’assistance aide les utilisateurs et dépanne leurs postes. Il reçoit uniquement les permissions nécessaires pour réinitialiser les mots de passe, déverrouiller les comptes et joindre des postes à `OU=NexGen-Tier2`.

Le script de cette étape se trouve dans [[../Ressources/Scripts/Phase2-Step2.ps1|Phase2-Step2]].

---

## Étape 3 : application des GPO de refus d’ouverture de session

Une fois les comptes d’administration créés, nous appliquons des restrictions qui empêchent les administrateurs d’un niveau de s’authentifier sur des ordinateurs d’un autre niveau non autorisé. Cela limite les déplacements latéraux et la collecte d’identifiants.

### Configuration des GPO

1. Ouvrir **Gestion de stratégie de groupe** (`gpmc.msc`).
2. Dans **Objets de stratégie de groupe**, créer trois GPO : `Tier0-DenyLogon`, `Tier1-DenyLogon` et `Tier2-DenyLogon`.
3. Pour chaque stratégie, configurer les **attributions des droits utilisateur** dans le chemin suivant :
`Computer Configuration` > `Policies` > `Windows Settings` > `Security Settings` > `Local Policies` > `User Rights Assignment`:
* **Refuser l’ouverture de session locale** (`SeDenyInteractiveLogonRight`)
* **Refuser l’ouverture de session par les services Bureau à distance** (`SeDenyRemoteInteractiveLogonRight`)
* **Refuser l’ouverture de session en tant que tâche** (`SeDenyBatchLogonRight`)
* **Refuser l’ouverture de session en tant que service** (`SeDenyServiceLogonRight`)


4. Ajouter à chaque stratégie les groupes de sécurité des autres niveaux. Par exemple, dans `Tier0-DenyLogon`, ajouter `GG-T1-Admins` et `GG-T2-Admins` aux listes de refus.
5. Lier chaque GPO à l’OU cible (par exemple, lier `Tier0-DenyLogon` à `OU=NexGen-Tier0` et à l’OU intégrée `Domain Controllers`).

---

## Vérification

Avant l’application des stratégies, le compte administrateur de niveau 1 (`adm-eyawil-t1`) peut s’authentifier et ouvrir une session sur l’ordinateur `NXG-WKS-FIN01` du même niveau :

[Avant le refus](https://ericyawilhit.netlify.app/videos/before-denygpo.mp4)

Après avoir lié la GPO `Tier0-DenyLogon` et exécuté `gpupdate /force`, les tentatives d’ouverture de session de `adm-eyawil-t1` sur le contrôleur de domaine sont explicitement refusées :

![Pasted image 20260824223753](../../../Images/Pasted%20image%2020260824223753.png)

[Après le refus](https://ericyawilhit.netlify.app/videos/after-denygpo.mp4)

___
## Étapes suivantes et améliorations envisagées

La restructuration des OU et les GPO de refus d’ouverture de session réduisent fortement l’exposition des identifiants, mais la sécurisation d’Active Directory est un processus continu. Dans la **partie 3**, nous nous appuierons sur ce modèle à niveaux pour mettre en place les mesures suivantes :

1. **Déployer des comptes de service gérés de groupe (gMSA) :**
   * Migrer les comptes de service vulnérables vers des gMSA afin d’automatiser la rotation de mots de passe de 120 caractères et de limiter leur utilisation aux SPN des hôtes autorisés.

2. **Mettre en place Windows LAPS :**
   * Déployer LAPS sur les serveurs de niveau 1 et les postes de niveau 2 pour générer des mots de passe `Administrator` locaux distincts et limiter les déplacements latéraux fondés sur des identifiants locaux partagés.

3. **Configurer des silos de stratégie d’authentification :**
   * Configurer les stratégies et silos d’authentification Active Directory pour restreindre l’émission des tickets Kerberos et empêcher les comptes de niveau 0 de s’authentifier auprès des noms principaux de service (SPN) de niveaux inférieurs, même en cas de défaillance des contrôles réseau.

4. **Télémétrie SIEM et ingénierie de détection (Wazuh) :**
   * Centraliser les journaux d’audit pour surveiller les tentatives d’ouverture de session entre les niveaux. Configurer des alertes sur les échecs d’authentification (événement 4625) et les élévations de privilèges dans les groupes de sécurité d’administration.