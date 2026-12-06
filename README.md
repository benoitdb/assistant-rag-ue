---
title: Assistant RAG réglementaire — fonds européens
emoji: 📘
colorFrom: blue
colorTo: indigo
sdk: docker
app_port: 7860
pinned: false
---

# Assistant RAG réglementaire — fonds européens de cohésion

Assistant documentaire qui répond en langage naturel sur la réglementation
des fonds européens de cohésion (FEDER, FSE+), pour l'aide à l'instruction
et à l'audit. Portfolio / démo, pas un outil de production — voir
l'avertissement affiché dans l'application.

Corpus V1 : Règlement (UE) 2021/1060, Décret n° 2022-608, Guide du porteur
de projet Centre-Val de Loire. Détails du projet et des choix techniques
dans [`CLAUDE.md`](CLAUDE.md) et [`docs/decisions/`](docs/decisions/) sur
le [dépôt GitHub](https://github.com/benoitdb/assistant-rag-ue).

## Méthode

Le projet est développé avec des agents de code, surtout Claude Code et
Codex.

- **Les agents suivent des règles écrites et versionnées.**
  [`AGENTS.md`](AGENTS.md) est la source unique, lue par tous les agents ;
  `CLAUDE.md` l'importe. Des règles communes à plusieurs projets s'y
  ajoutent ; elles ne sont pas publiées avec ce dépôt.
- **Le cadrage et les décisions avant le code** : le
  [document de cadrage](cadrage-projet5-rag-reglementaire.md) fait foi, les
  choix structurants sont dans [`docs/decisions/`](docs/decisions/).
- **Une pull request pour chaque changement** depuis le 21 août 2026, avec
  une CI (lint, format, tests hors réseau).
- **Les deux exigences du cadrage sont des tests** (citation exacte de la
  source, refus explicite hors corpus). Ils appellent le vrai modèle : la CI
  ne peut pas les lancer, ils se lancent en local avant de fusionner une PR
  qui touche le retrieval ou la génération.
- **Des versions exactes** et des mises à jour proposées chaque semaine par
  Dependabot ; ni hachage des dépendances, ni actions GitHub épinglées par
  commit.
