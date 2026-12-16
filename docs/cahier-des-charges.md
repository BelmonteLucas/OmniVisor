# Cahier des charges — OmniVisor

> Agent local de vérification de conformité d'un parc Windows / Active Directory et Linux.

| | |
|---|---|
| **Projet** | OmniVisor — projet annuel 5A, filière SI (Sécurité informatique) |
| **Équipe** | Lucas BELMONTE, Jakub WERLINSKI, Evan RATSIMANOHATRA |
| **Version du document** | 0.1 (cadrage T1) |
| **Statut** | Brouillon soumis à l'équipe |

Ce document est la référence du périmètre. Toute évolution passe par une pull request qui modifie ce fichier et une ligne dans l'[historique des versions](#historique-des-versions).

---

## Sommaire

1. [Contexte et besoin](#1-contexte-et-besoin)
2. [Objectifs et indicateurs de réussite](#2-objectifs-et-indicateurs-de-réussite)
3. [Utilisateurs et parties prenantes](#3-utilisateurs-et-parties-prenantes)
4. [Périmètre](#4-périmètre)
5. [Exigences fonctionnelles](#5-exigences-fonctionnelles)
6. [Contrôles de la V1](#6-contrôles-de-la-v1)
7. [Exigences de sécurité de l'outil](#7-exigences-de-sécurité-de-loutil)
8. [Exigences non fonctionnelles](#8-exigences-non-fonctionnelles)
9. [Architecture cible et environnement de test](#9-architecture-cible-et-environnement-de-test)
10. [Organisation, jalons et livrables](#10-organisation-jalons-et-livrables)
11. [Risques](#11-risques)
12. [Recette : comment on prouve que c'est fini](#12-recette--comment-on-prouve-que-cest-fini)
13. [Points ouverts](#13-points-ouverts)
14. [Glossaire](#14-glossaire)

---

## 1. Contexte et besoin

Les PME doivent de plus en plus prouver leur niveau de sécurité : questionnaires d'assureurs, exigences de leurs grands clients, et directive NIS 2 pour les entités concernées. Sans RSSI, elles répondent souvent sur la base de déclarations, sans vérification réelle du parc. Un audit externe coûte cher et ne donne qu'une photo à un instant donné.

Deux constats orientent la solution :

- **Les preuves doivent être constatées, pas déclarées.** Un contrôle lu directement sur la machine (BitLocker actif, SMBv1 désactivé, politique de mots de passe) vaut plus qu'une case cochée dans un questionnaire.
- **Les résultats sont sensibles.** Un rapport de conformité indique précisément où sont les failles. Il ne doit pas quitter l'entreprise : toute l'analyse se fait en local, sans service cloud externe.

### Référentiels visés

| Référentiel | Éditeur | Usage dans OmniVisor |
|---|---|---|
| Guide d'hygiène informatique (42 mesures) | ANSSI | Référentiel de base, V1 |
| ReCyF (référentiel cyber France pour NIS 2) | ANSSI | Second référentiel, V1 |
| CIS Benchmarks Windows / Linux | CIS | Source des paramètres techniques des contrôles |
| Exigences d'assureurs cyber | — | Après la V1 |

Un même scan alimente plusieurs référentiels : un contrôle technique est exécuté une seule fois puis rattaché à toutes les mesures qu'il couvre.

## 2. Objectifs et indicateurs de réussite

| ID | Objectif | Indicateur mesurable | Échéance |
|---|---|---|---|
| OBJ-1 | Scanner automatiquement un parc Windows/AD et Linux | Le lab complet est scanné par une seule commande, sans action manuelle sur les postes | Bêta T2 |
| OBJ-2 | Rattacher chaque écart à des mesures de référentiel | 100 % des contrôles retenus sont rattachés à au moins une mesure ANSSI et une mesure ReCyF (ou justifiés « non applicable ») | Bêta T2 |
| OBJ-3 | Montrer l'évolution de la conformité | Le score par référentiel augmente au scan suivant une correction, et l'historique le montre | Bêta T2 |
| OBJ-4 | Garantir que l'outil n'affaiblit pas le parc | Aucune vulnérabilité critique ou haute ouverte à la livraison sur l'agent et la console, après tests d'attaque documentés | T3 |
| OBJ-5 | Rendre la solution reproductible | Une personne extérieure à l'équipe installe la console et lance un scan en suivant la documentation | T3 |

## 3. Utilisateurs et parties prenantes

| Rôle | Qui | Ce qu'il attend |
|---|---|---|
| **Utilisateur principal** | Administrateur système interne ou prestataire informatique (ESN, infogérant) | Lancer un scan, voir les écarts, savoir quoi corriger |
| **Décideur / acheteur** | Dirigeant ou DSI de la PME | Un score lisible et des preuves à transmettre à un assureur ou un client |
| **Auditeur / tiers** | Assureur, client donneur d'ordre, auditeur | Des résultats vérifiables, datés et non falsifiables |
| **Jury et formateur** | ESGI | Une solution démontrable, testée, documentée et reproductible |

**Cible :** PME et ETI françaises de 20 à 500 postes, sous Windows et Active Directory, sans équipe sécurité dédiée.

## 4. Périmètre

### 4.1 Dans le périmètre de la V1

- Agent PowerShell pour les postes et serveurs Windows et l'Active Directory.
- Script d'audit pour les serveurs Linux (Debian / Ubuntu).
- 12 à 15 contrôles techniques choisis dans la [grille des contrôles](#6-contrôles-de-la-v1).
- Moteur de règles avec un fichier par référentiel : ajouter un référentiel ne demande aucune modification de code.
- Console web : score par référentiel, détail des écarts par machine, historique des scans.
- Communications chiffrées et résultats signés entre agents et console.
- Lab de démonstration Windows / AD / Linux reproductible.

### 4.2 Après la V1 (si le temps le permet, par priorité)

1. IA locale (modèle open source via Ollama) qui **explique** les écarts et propose une remédiation. Elle ne décide jamais de la conformité : seuls les contrôles décident.
2. Export du rapport en PDF.
3. Questionnaire pour les mesures organisationnelles (gouvernance, continuité, gestion d'incident) que les contrôles techniques ne peuvent pas constater.
4. Référentiel « exigences assureurs ».

### 4.3 Hors périmètre

- Correction automatique des écarts (OmniVisor constate, l'administrateur corrige).
- Postes macOS, Microsoft 365 / Entra ID, cloud public.
- Scan réseau actif ou test d'intrusion du parc client.
- Hébergement SaaS des résultats.


## Historique des versions

| Version | Date | Modifications |
|---|---|---|
| 0.1 | Décembre 2026 | Première version issue du cadrage : besoin, périmètre, exigences, contrôles, risques, recette |
