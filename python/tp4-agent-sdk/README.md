# TP 4 — L'agent d'atelier avec l'Agent SDK

**Durée : 2 h.** Jour 1, après le module 4.

## Ce que vous construisez

La version 1 de l'agent d'atelier, utilisable par un chef d'équipe. En sortant du TP, il sait :

- répondre sur les arrêts et les ordres de fabrication, à partir des données ;
- tenir une conversation : « Et combien de temps a-t-il duré ? » est compris ;
- afficher chacun de ses appels d'outil ;
- créer une demande d'intervention, après validation par une personne ;
- lire une procédure de maintenance ;
- discuter dans une interface web, sur votre poste.

Vous ne modifiez qu'un fichier, `exercice/agent.py`. Trois programmes déjà écrits s'en servent.

## Ce que vous travaillez (module 4)

- **Les pièces d'un agent** : le prompt système (rôle, contexte, règles, format), les outils, la session, les garde-fous, les traces.
- **Lire ou agir** : un outil de lecture s'exécute d'office, un outil d'action attend un accord.
- **L'Agent SDK** : la boucle du TP 2 s'appelle `query`. Vos outils se déclarent avec `@tool` et se regroupent avec `create_sdk_mcp_server`.
- **Les options de l'agent** : `model`, `system_prompt`, `mcp_servers`, `tools`, `allowed_tools`, `max_turns`.
- **La session** : `session_id` et `resume` pour reprendre une conversation.
- **Les garde-fous et les traces** : `can_use_tool` pour la validation, un hook `PreToolUse` pour le journal, la limite de tours.
- **Un outil intégré du SDK** : `Read`, soumis aux mêmes règles que vos outils.

## Le lien avec le module 4

Chaque étape met en place une pièce de l'agent vue en cours, avec le mécanisme présenté sur la slide.

| Étape | La pièce | Le mécanisme du SDK | La slide du module 4 |
|---|---|---|---|
| 1 à 3 | La boucle et les outils | `query` fait tourner la boucle ; `@tool` déclare un outil, `create_sdk_mcp_server` les regroupe, les options les branchent | « La boucle s'appelle query », « Un outil, c'est une fiche et votre fonction » |
| 4 | Le prompt système | l'option `system_prompt` | « Le prompt système est un contrat » |
| 5 | La session | le `session_id` du dernier message, repris avec `resume` | « Sans session, l'agent oublie tout », « session_id et resume » |
| 6 | La trace | un hook `PreToolUse`, appelé avant chaque outil | « Tracer : un hook par outil, un bilan à la fin » |
| 7 | Un garde-fou : l'accord avant d'agir | `can_use_tool` pour l'outil d'action, `allowed_tools` pour la lecture | « Trois garde-fous, trois options du SDK » |
| 8 | Un outil intégré | l'option `tools` avec `Read`, limité par la même fonction de permission | « Un outil, c'est une fiche et votre fonction » |

## Installation

1. Vérifier que le fichier `.env` à la racine du dépôt contient votre clé API.
2. Dans ce dossier, installer les dépendances :

   ```bash
   pip install -r requirements.txt
   ```

Toutes les commandes se lancent depuis ce dossier.

## Les fichiers

Vous ne modifiez qu'un fichier : `exercice/agent.py`. Il décrit l'agent. Trois programmes déjà écrits s'en servent :

| Fichier | Ce qu'il fait |
|---|---|
| `exercice/agent.py` | **À compléter.** Les outils, le prompt système, les règles de l'agent. |
| `exercice/question.py` | Pose une seule question, comme au TP 2. |
| `exercice/terminal.py` | Une conversation dans le terminal. |
| `exercice/interface.py` | Une interface de discussion dans le navigateur, avec Chainlit. |
| `procedures/` | Deux procédures de maintenance, que l'agent pourra lire. |

Les étapes sont rappelées en commentaire dans `exercice/agent.py`.

## Partie 1 — Le même agent, sans la boucle (20 min)

1. Déclarer le second outil, `lire_ordre_fabrication`, avec `@tool`.
2. Regrouper les deux outils avec `create_sdk_mcp_server`.
3. Écrire `creer_options` : `model`, `system_prompt`, `mcp_servers`, `tools`, `allowed_tools`, `max_turns`, `setting_sources`.

```bash
python exercice/question.py
```

Résultat attendu : la même réponse qu'au TP 2 (7 h 42, défaut d'éjection, OF-2231 à 1 740 sur 3 000), avec le nombre de tours et le coût.

Comparez avec votre `agent.py` du TP 2 : où est passée la boucle ? Et que coûte une demande, par rapport au TP 2 ?

## Partie 2 — Un agent utilisable (45 min)

À chaque étape, relancez la conversation dans le terminal pour voir l'effet :

```bash
python exercice/terminal.py
```

4. **Le prompt système.** Réécrivez `SYSTEME` en quatre parties : rôle, contexte, règles, format.
5. **La session.** Ajoutez `resume=session_id` dans `creer_options`. Demandez « Pourquoi la presse 4 s'est-elle arrêtée ce matin ? », puis « Et combien de temps a-t-il duré ? ». Essayez avant et après.
6. **La trace.** Écrivez un hook `PreToolUse` qui affiche chaque appel d'outil.
7. **Un outil d'action.** Déclarez `creer_demande_intervention`, sans l'autoriser d'office, et écrivez la fonction de permission branchée sur `can_use_tool`. Demandez « Crée une demande d'intervention pour ce défaut, priorité haute. » : le terminal doit vous demander de valider. Refusez une fois, validez une fois, puis ouvrez `demandes_intervention.json`.
8. **Un outil intégré du SDK.** Autorisez `Read`, limité au dossier `procedures/`. Demandez « Que dit la procédure pour ce défaut ? ».

Pour le harnais, un outil est un outil : `Read` vient du SDK, `lister_arrets` vient de vous, et les deux passent par les mêmes règles.

## Partie 3 — L'interface de discussion (30 min)

```bash
chainlit run exercice/interface.py
```

Ouvrez http://localhost:8000 et refaites la même conversation. Lisez `exercice/interface.py` : c'est le même `query`, avec deux boutons à la place de la question du terminal.

## Partie 4 — À vous (25 min)

Exploration libre : il n'y a pas de corrigé pour cette partie. Quelques pistes, au choix :

- **Un troisième outil** : `lister_controles_qualite`, en reprenant celui du TP 3, puis demandez un bilan complet de la presse 4.
- **Un second outil d'action**, par exemple annuler une demande d'intervention, lui aussi soumis à validation.
- **Un hook `PostToolUse`** qui signale un résultat d'outil de plus de 2 000 caractères.
- **Un budget** : ajoutez `max_budget_usd` avec un montant très bas et regardez comment l'agent s'arrête.
- **Le niveau de raisonnement** : ajoutez `effort` (`"low"`, puis `"high"`) et comparez les réponses et le coût.
- **Une relecture, comme au TP 3** : après la réponse, relancez `query` avec `resume` et une consigne de relecture.
- **Un autre modèle** : changez `MODELE` dans le fichier `.env`.
- **Le prompt système** : retirez une règle et cherchez la question qui met l'agent en défaut.

## Solution

`solution/agent.py` est le fichier `exercice/agent.py` une fois les huit étapes terminées. Ses commentaires « Pourquoi » expliquent les choix. Comparez-le au vôtre.

Les trois programmes (`question.py`, `terminal.py`, `interface.py`) n'existent que dans `exercice/` : il n'y a rien à y corriger. Pour voir tourner la solution, copiez `solution/agent.py` à la place de `exercice/agent.py`, puis relancez-les.
