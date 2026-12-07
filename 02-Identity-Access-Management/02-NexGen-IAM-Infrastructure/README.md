# NexGen IAM Infrastructure

## Description

Serie de laboratoires construisant progressivement une infrastructure souveraine de gestion des identites et des acces pour l'entreprise NexGen Solution.

Le parcours couvre l'annuaire centralise, l'authentification unique, le controle d'acces base sur les roles, l'audit Active Directory et le durcissement des privileges.

## Objectifs

- Centraliser les identites avec FreeIPA
- Enroler des postes Linux dans un domaine
- Implementer une authentification unique avec Keycloak
- Proteger les applications avec OpenID Connect et SAML
- Appliquer le principe du moindre privilege
- Auditer et durcir un domaine Active Directory

## Labs

| Lab | Contenu |
|---|---|
| [Lab 1 - FreeIPA, Keycloak et SSO](NexGen%20Lab%201/README.md) | Source de verite unique, LDAP, Kerberos, enrollement Fedora et federation avec Gitea et Grafana |
| [Lab 2 - RBAC et Nextcloud](NexGen%20Lab%202/README.md) | Roles, groupes FreeIPA, JWT, OpenID Connect et provisioning JIT |
| [Lab 3 - Audit et durcissement AD](NexGen%20Lab%203/README.md) | Audit des comptes privilegies, emergency audit, tiering model et hardening avance |

## Ressources

Le dossier [Ressources](Ressources/) contient les fichiers Docker Compose et les topologies utilises dans les labs.

## Technologies

- FreeIPA
- Keycloak
- OpenLDAP
- Kerberos
- Active Directory
- Gitea
- Grafana
- Nextcloud
- Docker
- Rocky Linux et Fedora
