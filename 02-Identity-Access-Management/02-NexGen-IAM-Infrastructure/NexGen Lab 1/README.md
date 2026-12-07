# NexGen Lab 1 - Le coeur de l'identite

## Contexte

NexGen Solution souhaite remplacer ses identifiants disperses par une source de verite unique. Ce laboratoire met en place l'annuaire FreeIPA, les postes membres du domaine et le SSO vers les applications internes.

## Objectifs

- Deployer un serveur FreeIPA
- Centraliser les utilisateurs, groupes et politiques
- Integrer LDAP, Kerberos, DNS et PKI
- Enroler une machine Fedora
- Configurer le SSO avec Keycloak
- Integrer Gitea avec OIDC
- Integrer Grafana avec SAML

## Architecture

- Serveur FreeIPA : autorite LDAP, Kerberos, DNS et PKI
- Serveur Keycloak : federation et fournisseur d'identite
- Poste Fedora : machine membre du domaine
- Gitea : application colaborative avec SSO
- Grafana : application de supervision avec federation SAML

## Documentation detaillee

- [NexGen Lab 1.md](NexGen%20Lab%201.md)

## Technologies

FreeIPA, LDAP, LDAPS, Kerberos, DNS, Keycloak, OIDC, SAML, Gitea, Grafana, Rocky Linux, Fedora
