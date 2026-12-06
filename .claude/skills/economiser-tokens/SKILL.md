---
name: economiser-tokens
description: Réduit la consommation de tokens (contexte et sortie) pendant une session. À utiliser quand l'utilisateur demande d'économiser des tokens, d'être bref, de réduire les coûts, ou quand le contexte devient long. Déclencheurs : "économise les tokens", "sois concis", "moins verbeux", "réduis le contexte", "token", "coût".
---

# Économiser les tokens

Objectif : obtenir le même résultat avec le moins de tokens lus et écrits.

## 1. Réponses (tokens de sortie)

- Répondre directement, sans préambule ni reformulation de la question.
- Pas de récapitulatif final qui répète ce qui vient d'être fait.
- Listes courtes plutôt que paragraphes ; une phrase suffit souvent.
- Ne montrer du code que s'il est demandé ou indispensable ; préférer `fichier:ligne`.
- Pour une modification, montrer uniquement le diff ou la partie changée, jamais le fichier entier.
- Ne pas proposer d'alternatives non demandées : donner une recommandation.

## 2. Lecture (tokens de contexte)

- Chercher avant de lire : `Grep`/`Glob` (ou `grep -n`, `rg -l`) pour localiser, puis lire seulement la plage utile (`Read` avec `offset`/`limit`, ou `sed -n '120,160p'`).
- Ne jamais relire un fichier déjà lu ou qu'on vient de modifier.
- Filtrer les sorties de commandes : `| head -50`, `| tail -20`, `--quiet`, `-q`, `--oneline`, `wc -l` d'abord pour jauger.
- Éviter les gros fichiers générés (lockfiles, `dist/`, `node_modules/`, minifiés, logs) sauf nécessité.
- Pour les tests : lancer seulement le test ciblé, et n'afficher que les échecs.

## 3. Outils et agents

- Regrouper les appels d'outils indépendants dans un même message.
- Ne pas lancer de sous-agent sauf demande explicite : chacun repart de zéro et recharge le contexte.
- Pour une recherche large dont seule la conclusion compte, un agent `Explore` garde les sorties hors du contexte principal.
- Préférer les éditions ciblées (`Edit`, `sed`) à la réécriture complète d'un fichier.

## 4. Gestion de session

- Suggérer `/compact` quand la conversation devient longue, ou `/clear` en changeant de tâche.
- Garder les instructions permanentes courtes dans `CLAUDE.md` (elles sont chargées à chaque tour).
- Utiliser un modèle plus léger (`/model`) pour les tâches simples.

## Checklist rapide

1. Ai-je vraiment besoin de lire ce fichier en entier ?
2. Ma sortie de commande est-elle filtrée ?
3. Ma réponse contient-elle une phrase inutile ? La supprimer.
