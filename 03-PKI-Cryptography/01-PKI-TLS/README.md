# PKI & TLS

## Description

Laboratoire de mise en oeuvre d'une infrastructure a cles publiques interne. Il detaille la creation d'une autorite racine, d'une autorite intermediaire, l'emission de certificats, la validation TLS et la gestion des revocations.

## Objectifs

- Comprendre la hierarchie des autorites de certification
- Creer une Root CA et une Intermediate CA
- Emettre des certificats serveur X.509
- Configurer HTTPS avec Apache
- Distribuer la confiance aux clients
- Comprendre les mecanismes CRL et OCSP

## Topologie

| Machine | Role | Adresse |
|---|---|---|
| ca1.cyber.local | Root CA et Intermediate CA | 192.168.122.20 |
| dns.cyber.local | DNS | 192.168.122.10 |
| www.cyber.local | Serveur Web | 192.168.122.30 |

## Documentation detaillee

- [Partie 1 - Installation et emission](Partie%201.md)
- [Partie 2 - CRL et OCSP](Partie%202%20-%20CRL%20%26%20OSCP.md)

## Technologies

OpenSSL, X.509, PKI, TLS, Apache, DNS, CRL, OCSP
