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

## 5. Exigences fonctionnelles

Priorités selon la méthode MoSCoW : **M** (indispensable à la bêta), **S** (attendu au T3), **C** (souhaitable), **W** (exclu de cette année).

| ID | Exigence | Priorité | Critère d'acceptation |
|---|---|---|---|
| EF-01 | L'agent Windows exécute les contrôles Windows/AD retenus et produit un résultat structuré (JSON) | M | Sur le poste « mal configuré », chaque contrôle retourne un statut conforme / non conforme / erreur avec la valeur constatée |
| EF-02 | Le script Linux exécute les contrôles Linux retenus avec le même format de sortie | M | Même format de résultat que EF-01, validé par un schéma JSON |
| EF-03 | Les résultats sont envoyés à la console de façon authentifiée | M | Un agent non enrôlé est refusé par la console |
| EF-04 | Le moteur de règles charge un fichier par référentiel (YAML ou JSON) | M | Ajouter un fichier de référentiel de test fait apparaître un nouveau score sans changer le code |
| EF-05 | Chaque contrôle est rattaché à une ou plusieurs mesures de référentiel | M | La console affiche, pour un écart, la ou les mesures ANSSI et ReCyF concernées |
| EF-06 | La console calcule un score par référentiel et par machine | M | Le calcul est documenté et reproductible à la main sur un exemple |
| EF-07 | La console conserve l'historique des scans | M | Deux scans successifs sont comparables et l'évolution du score est affichée |
| EF-08 | Authentification des utilisateurs de la console | M | Accès refusé sans compte, mots de passe hachés (Argon2 ou bcrypt) |
| EF-09 | Gestion des rôles dans la console (administrateur, lecteur) | S | Un lecteur ne peut ni enrôler un agent ni supprimer un scan |
| EF-10 | Explication des écarts par une IA locale | S | L'explication cite le contrôle et la mesure, et n'appelle aucun service externe |
| EF-11 | Export PDF du rapport de conformité | S | Le PDF reprend score, écarts, preuves et date du scan |
| EF-12 | Questionnaire des mesures organisationnelles | C | Les réponses entrent dans le score avec la mention « déclaratif » |
| EF-13 | Correction automatique des écarts | W | — |

## 6. Contrôles de la V1

La grille complète est tenue dans le tableur de l'équipe (onglet « Les checks »). Elle compte 27 contrôles candidats : 16 Windows / AD (W1 à W16) et 11 Linux (L1 à L11), chacun avec sa cible, son référentiel source, sa pertinence, sa charge, sa priorité et son responsable.

Pour respecter la limite de 12 à 15 contrôles, la sélection V1 retient des contrôles **P1**, en privilégiant ceux à charge faible, et ajoute BitLocker (W11, P2) parce qu'il fait partie du scénario de démonstration :

| ID | Contrôle | Cible | Source | Responsable |
|---|---|---|---|---|
| W1 | Politique de mots de passe | Win/AD | CIS / ANSSI | Lucas |
| W3 | Comptes dont le mot de passe n'expire jamais | Win/AD | CIS | Lucas |
| W5 | Compte Invité désactivé | Win/AD | CIS | Lucas |
| W6 | Inventaire des administrateurs | AD | ANSSI | Lucas |
| W7 | LAPS déployé | AD | Microsoft / ANSSI | Lucas |
| W9 | Signature SMB requise et SMBv1 désactivé | Win/AD | CIS | Lucas |
| W11 | BitLocker actif | Win | CIS / ISO 27001 | Jakub |
| W12 | Defender actif et à jour | Win | CIS | Jakub |
| W13 | Correctifs Windows appliqués | Win | CIS / ANSSI | Jakub |
| W14 | Pare-feu Windows actif sur tous les profils | Win | CIS | Jakub |
| W16 | Journalisation d'audit | Win/AD | CIS | Jakub |
| L1 | Connexion SSH root désactivée | Linux | CIS / ANSSI | Jakub |
| L2 | Authentification SSH par clé uniquement | Linux | CIS / ANSSI | Jakub |
| L5 | Mises à jour automatiques | Linux | CIS / ANSSI | Evan |
| L11 | sudoers sans NOPASSWD | Linux | CIS / ANSSI | Evan |

Cette sélection de 15 contrôles est une **proposition** : la colonne « Retenu ? » de la grille doit être validée par l'équipe (voir [points ouverts](#13-points-ouverts)). Les autres contrôles restent candidats pour le T3.

Pour chaque contrôle retenu, la fiche technique (dans `docs/controles/`) précise : la méthode de collecte, la valeur attendue, les mesures de référentiel rattachées et la façon de reproduire l'écart dans le lab.

## 7. Exigences de sécurité de l'outil

L'agent s'exécute avec des droits élevés sur tout le parc : compromettre OmniVisor reviendrait à compromettre le client. La sécurité de l'outil fait donc partie du livrable.

| ID | Exigence | Priorité | Vérification |
|---|---|---|---|
| ES-01 | Moindre privilège : l'agent n'utilise que les droits nécessaires à la lecture, il n'écrit rien sur la machine auditée en dehors de son répertoire | M | Revue du code et liste des droits documentée |
| ES-02 | Communications agent → console en TLS mutuel (certificat par agent) | M | Une connexion sans certificat client valide est rejetée |
| ES-03 | Résultats signés par l'agent et vérifiés par la console | M | Un résultat modifié après signature est refusé et journalisé |
| ES-04 | Aucun secret en clair dans le dépôt ni dans les fichiers de configuration | M | Analyse automatique des secrets en CI (gitleaks ou équivalent) |
| ES-05 | Console protégée contre les attaques web courantes (OWASP Top 10) | M | Tests documentés : injection, XSS, CSRF, contrôle d'accès |
| ES-06 | Journalisation des actions de la console (connexions, enrôlements, suppressions) | S | Les journaux permettent de retracer qui a fait quoi |
| ES-07 | Modèle de menaces de l'agent et de la console (STRIDE) | S | Document dans `docs/securite/`, mis à jour au T3 |
| ES-08 | Tests d'attaque sur l'agent et la console avant livraison | S | Rapport de tests avec correctifs ou risques acceptés |
| ES-09 | Dépendances analysées pour les vulnérabilités connues | S | Analyse en CI, aucune vulnérabilité critique non traitée |
| ES-10 | IA locale sans accès réseau sortant ni capacité d'action | S | Le conteneur de l'IA n'a pas de route vers Internet |

## 8. Exigences non fonctionnelles

| ID | Exigence | Cible |
|---|---|---|
| ENF-01 | Données locales | Aucune donnée de scan ne sort de l'infrastructure du client |
| ENF-02 | Installation reproductible | Console installable par `docker compose up` et un fichier de configuration documenté |
| ENF-03 | Performance | Scan complet d'un poste en moins de 2 minutes ; console fluide jusqu'à 500 machines (à vérifier par test de charge) |
| ENF-04 | Fiabilité | Un contrôle qui échoue renvoie « erreur » sans bloquer les autres contrôles |
| ENF-05 | Extensibilité | Un contrôle ou un référentiel s'ajoute sans modifier le cœur du moteur |
| ENF-06 | Traçabilité | Chaque résultat garde la date, la machine, la version de l'agent et la version du référentiel |
| ENF-07 | Qualité | Tests unitaires sur le moteur de règles et le calcul de score, exécutés en CI à chaque pull request |
| ENF-08 | Langue | Interface et documentation en français |
| ENF-09 | Compatibilité | Windows 10/11, Windows Server 2019 et plus récent, PowerShell 5.1 ; Debian 12 et Ubuntu 22.04 et plus récent |
| ENF-10 | Licences | Uniquement des composants open source compatibles avec une diffusion publique du dépôt |

## 9. Architecture cible et environnement de test

### 9.1 Composants

```
 Parc audité                              Console OmniVisor (Docker)
┌─────────────────────┐                ┌──────────────────────────────┐
│ Agent PowerShell    │── TLS mutuel ─▶│ API de collecte              │
│ (postes, AD)        │  résultats     │  └ vérification signature   │
├─────────────────────┤  signés        │ Moteur de règles             │
│ Script Linux        │───────────────▶│  └ un fichier / référentiel │
└─────────────────────┘                │ Base de données (historique) │
                                       │ Interface web (scores)       │
                                       │ IA locale (Ollama, après V1) │
                                       └──────────────────────────────┘
```

Les choix de langage, de framework web et de base de données sont à justifier dans `docs/architecture/` sous forme de décisions d'architecture courtes (contexte, options, décision, conséquences).

### 9.2 Lab de démonstration

Le lab tourne sur le serveur de virtualisation de l'équipe. Il est décrit ici par rôle uniquement ; les adresses et noms d'hôtes ne sont pas publiés dans ce dépôt.

| Machine | Rôle | RAM indicative | Responsable |
|---|---|---|---|
| Windows Server | Contrôleur de domaine (AD, DNS, GPO) | 4 à 6 Go | Lucas |
| Windows 11 n° 1 | Poste « bien configuré » | 4 Go | Lucas |
| Windows 11 n° 2 | Poste « mal configuré » | 4 Go | Lucas |
| Linux | Serveur de fichiers ou web | 2 Go | Evan |
| Linux | Console centrale (serveur, base, tableau de bord) | 4 Go | Jakub |
| Linux | IA locale (Ollama) | 8 à 12 Go | Evan |

Les licences Windows d'évaluation expirent : un script de reconstruction du lab (création des VM, promotion du domaine, application des configurations « bonne » et « mauvaise ») est prévu pour le remonter rapidement.

## 10. Organisation, jalons et livrables

### 10.1 Rôles

| Membre | Responsabilité principale |
|---|---|
| Lucas BELMONTE | Agents et contrôles Windows / AD, lab Windows |
| Jakub WERLINSKI | Plateforme et sécurité : communications, console, stockage des résultats |
| Evan RATSIMANOHATRA | Moteur de règles, référentiels, contrôles Linux, IA locale |

Le lab, les tests et la documentation sont partagés.

### 10.2 Outils

| Besoin | Outil |
|---|---|
| Code, revues, releases | GitHub (branches + pull requests relues, tags par version) |
| Suivi des tâches | Trello |
| Planning et grille des contrôles | Tableur partagé (Gantt et onglets de cadrage) |
| Intégration continue | GitHub Actions : tests, lint, analyse des secrets et des dépendances |

### 10.3 Jalons

| Jalon | Date | Livrables |
|---|---|---|
| Fiche de lancement | 11 octobre 2026 | Fiches projet annuel et EngrainaGES (fait) |
| Cadrage (T1, sans note) | Décembre 2026 | Ce cahier des charges, grille des contrôles, lab, dépôt et tableau initialisés, premier contrôle de bout en bout |
| **Rendu T2 — bêta** | **11 avril 2027, 23h59** | Version bêta exécutable, rapport intermédiaire (~30 pages), vidéo de démonstration, installation reproductible, dépôt à jour avec tags |
| **Rendu T3 — livraison finale** | **11 juillet 2027, 23h59** | Rapport final, version livrée, preuves accessibles au jury |
| Soutenance | Juillet 2027 (date SI à confirmer) | Présentation et démonstration |

### 10.4 Jalons internes proposés

| Fin | Objectif |
|---|---|
| Janvier 2027 | Un contrôle Windows et un contrôle Linux remontent jusqu'à la console |
| Février 2027 | Tous les contrôles V1, moteur de règles avec les deux référentiels, TLS mutuel |
| Mars 2027 | Score, historique, scénario de démo complet, gel des fonctionnalités de la bêta |
| Mai 2027 | Signature des résultats, rôles, IA locale |
| Juin 2027 | Tests d'attaque, corrections, export PDF, documentation finale |

## 11. Risques

| ID | Risque | Probabilité | Impact | Mesure |
|---|---|---|---|---|
| R1 | Trop de contrôles ou de référentiels, rien n'est fini | Haute | Fort | Limite de 15 contrôles en V1, priorités MoSCoW, gel des fonctionnalités en mars |
| R2 | Rattachement contrôle ↔ mesure ReCyF imprécis ou contestable | Moyenne | Fort | Chaque rattachement cite l'article ou la mesure, revue croisée par un second membre |
| R3 | Expiration des licences Windows d'évaluation | Haute | Moyen | Script de reconstruction du lab, snapshots avant démo |
| R4 | L'agent devient une faille sur le parc | Moyenne | Fort | Exigences ES-01 à ES-10, modèle de menaces, tests d'attaque |
| R5 | Ressources du serveur insuffisantes (IA locale gourmande) | Moyenne | Moyen | IA après la V1, modèle léger, arrêt des VM non utilisées |
| R6 | Évolution du ReCyF ou des textes NIS 2 en cours d'année | Moyenne | Faible | Référentiels versionnés dans des fichiers séparés du code |
| R7 | Indisponibilité d'un membre | Moyenne | Moyen | Revues croisées, documentation au fil de l'eau, aucune brique connue d'une seule personne |
| R8 | Fuite d'informations sur l'infrastructure via le dépôt public | Faible | Fort | Aucune IP, aucun nom d'hôte, aucun secret ; analyse des secrets en CI |

## 12. Recette : comment on prouve que c'est fini

La bêta est validée quand le **scénario de référence** passe de bout en bout, filmé pour la vidéo de démonstration :

1. Le lab est remis dans son état initial par le script de reconstruction.
2. Un scan complet est lancé depuis la console.
3. OmniVisor détecte sur le poste « mal configuré » : BitLocker inactif, SMBv1 activé, un compte administrateur dont le mot de passe n'expire jamais.
4. Chaque écart est affiché avec les mesures du guide d'hygiène ANSSI et du ReCyF qu'il concerne.
5. L'administrateur corrige les trois écarts sur le poste.
6. Un second scan est lancé : les trois contrôles passent au vert et le score de chaque référentiel augmente.
7. L'historique montre les deux scans et l'évolution.

En complément, chaque exigence marquée **M** a un test (automatique quand c'est possible) référencé dans une matrice de traçabilité exigence → test → résultat, tenue dans `docs/recette/`. Le poste « bien configuré » sert de témoin : il ne doit remonter aucun faux positif sur les contrôles retenus.

## 13. Points ouverts

| # | Question | Qui tranche | Échéance |
|---|---|---|---|
| 1 | Valider la liste des 12 à 15 contrôles V1 (colonne « Retenu ? ») | Équipe | Janvier 2027 |
| 2 | Choix du langage et du framework de la console, et de la base de données | Jakub, avec l'équipe | Janvier 2027 |
| 3 | Format des fichiers de référentiel (YAML ou JSON) et du résultat d'agent | Evan | Janvier 2027 |
| 4 | Mode de déploiement de l'agent Windows (GPO, tâche planifiée, exécution distante) | Lucas | Février 2027 |
| 5 | Méthode de calcul du score (pondération par criticité ou non) | Evan | Février 2027 |
| 6 | Date de soutenance pour la filière SI | Formateur | À confirmer |

## 14. Glossaire

| Terme | Définition |
|---|---|
| **ANSSI** | Agence nationale de la sécurité des systèmes d'information |
| **CIS** | Center for Internet Security, éditeur des benchmarks de configuration |
| **LAPS** | Local Administrator Password Solution : mots de passe d'administrateur local uniques par poste |
| **MoSCoW** | Méthode de priorisation : Must, Should, Could, Won't |
| **NIS 2** | Directive européenne sur la sécurité des réseaux et des systèmes d'information |
| **ReCyF** | Référentiel publié par l'ANSSI pour la mise en œuvre de NIS 2 en France |
| **STRIDE** | Méthode de modélisation des menaces (usurpation, falsification, répudiation, divulgation, déni de service, élévation de privilèges) |
| **TLS mutuel** | Chiffrement où le client et le serveur présentent chacun un certificat |

---

## Historique des versions

| Version | Date | Modifications |
|---|---|---|
| 0.1 | Décembre 2026 | Première version issue du cadrage : besoin, périmètre, exigences, contrôles, risques, recette |
