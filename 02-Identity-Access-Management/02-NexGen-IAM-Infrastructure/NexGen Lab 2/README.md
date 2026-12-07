# NexGen Lab 2 - RBAC et Nextcloud

## Contexte

Le laboratoire fait evoluer l'infrastructure du Lab 1 pour appliquer un controle d'acces base sur les roles dans Nextcloud. Les droits sont determines automatiquement a partir des groupes FreeIPA transmis par Keycloak.

## Objectifs

- Ajouter des groupes fonctionnels dans FreeIPA
- Provisionner les utilisateurs dynamiquement
- Transmettre les groupes dans un jeton OIDC
- Integrer Nextcloud avec Keycloak
- Restreindre les dossiers RH et Developpement
- Mettre en pratique RBAC et JIT

## Architecture

| Utilisateur | Groupe FreeIPA | Perimetre Nextcloud |
|---|---|---|
| alice | hr-empl | NexGen-RH |
| bob | dev-empl | NexGen-Dev |

## Documentation detaillee

- [NexGen Lab 2.md](NexGen%20Lab%202.md)

## Technologies

FreeIPA, Keycloak, OpenID Connect, JWT, Nextcloud, Docker, RBAC
