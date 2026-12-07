# PKI - Signature numerique PAdES

## Description

Laboratoire montrant comment utiliser une PKI pour signer durablement des diplômes numeriques. Le scenario utilise une autorite ministérielle, une universite, un signataire rectoral et SoftHSM2.

## Objectifs

- Comprendre PKCS#11
- Utiliser un HSM logiciel avec SoftHSM2
- Emettre une chaine de certificats
- Signer des documents PDF
- Implementer une signature PAdES avec LTV
- Verifier l'authenticite et l'integrite avec Adobe Acrobat

## Topologie

| Machine | Role |
|---|---|
| mesri-ca | Root CA |
| ucad-ca | Intermediate CA |
| recteur | Signataire PDF |
| dns | Resolution DNS |
| client | Verification Adobe Reader |
| crl-server | Publication des revocations |

## Documentation detaillee

- [Documentation](Documentation.md)

## Technologies

OpenSSL, SoftHSM2, PKCS#11, GnuTLS, PyHanko, PAdES-LTV, PDF, CRL
