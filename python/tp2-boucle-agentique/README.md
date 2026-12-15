# TP 2 — La boucle agentique écrite à la main

**Durée : 35 minutes.** Jour 1, après le module 2.

## Ce que vous construisez

Le premier agent de l'application. Il reçoit la question d'un chef d'équipe :

> Pourquoi la presse 4 s'est-elle arrêtée ce matin, et où en est l'ordre de fabrication qui était en cours ?

Il décide lui-même d'appeler `lister_arrets`, puis `lire_ordre_fabrication`, et répond à partir des données de l'atelier : la presse 4 s'est arrêtée à 7 h 42 pour un défaut d'éjection, pendant l'OF-2231, qui en est à 1 740 pièces sur 3 000.

Les deux outils sont fournis. Vous écrivez la boucle qui les fait fonctionner.

## Ce que vous travaillez (module 2)

- **L'outil** : un nom, une description et des paramètres pour le modèle, une fonction pour votre code. Le modèle ne voit que le texte de la description.
- **L'appel d'outil** : le modèle demande (`tool_use`), votre code exécute et renvoie le résultat (`tool_result`). Rien n'est automatique.
- **La boucle agentique** : appeler, exécuter, renvoyer, recommencer, jusqu'à une réponse en texte ou la limite de tours. C'est le harnais minimal.
- **La session** : elle grossit à chaque tour, et elle est renvoyée en entier à chaque appel. Chaque tour coûte plus cher que le précédent.
- **Trois pannes classiques**, dans les énigmes : une description d'outil trop vague, un résultat d'outil trop long, une boucle sans fin.

## Installation

1. Vérifier que le fichier `.env` à la racine du dépôt contient votre clé API.
2. Dans ce dossier, installer les dépendances :

   ```bash
   pip install -r requirements.txt
   ```

   Si pip refuse d'installer hors d'un environnement virtuel : `python -m venv .venv` puis `source .venv/bin/activate` (Windows : `.venv\Scripts\activate`).

Toutes les commandes se lancent depuis ce dossier.

## Partie 1 — Écrire la boucle (20 min)

Ouvrez `exercice/agent.py`. Le fichier contient déjà :

- les deux outils, `lister_arrets` et `lire_ordre_fabrication` : la fonction que votre code exécute, et la description que le modèle lit ;
- le prompt système et la question à poser ;
- la session, qui commence avec la question.

Il manque la boucle. À chaque tour :

1. appeler le modèle avec `client.messages.create(...)`, en lui passant le prompt système, les outils et la session ;
2. ajouter sa réponse à la session ;
3. s'il ne demande aucun outil (`stop_reason` différent de `"tool_use"`), afficher le texte et s'arrêter ;
4. sinon, exécuter chaque outil demandé et ajouter les résultats à la session ;
5. s'arrêter si la limite de tours est atteinte.

```bash
python exercice/agent.py
```

Résultat attendu : l'agent appelle `lister_arrets`, puis `lire_ordre_fabrication`, et répond que la presse 4 s'est arrêtée à 7 h 42 pour un défaut d'éjection pendant l'OF-2231, avec l'avancement de cet ordre.

Repères :

- la session est le paramètre `messages` de l'API ;
- une demande d'outil est un bloc de type `"tool_use"` dans la réponse, avec `name`, `input` et `id` ;
- un résultat d'outil est un bloc `"tool_result"`, qui reprend cet `id` dans `tool_use_id` ;
- tous les résultats d'un tour vont dans un seul message de rôle `"user"`.

## Partie 2 — Trois énigmes (15 min, ensemble)

Trois agents déjà écrits, dans `enigmes/`. Chacun tourne, et chacun a un défaut. Posez-leur la même question :

> Quels arrêts a eus la presse 4 cette semaine ?

```bash
python enigmes/enigme1.py
python enigmes/enigme2.py
python enigmes/enigme3.py
```

| Énigme | Ce que vous observez |
|---|---|
| 1 | L'agent ne trouve aucun arrêt, alors que la presse 4 en a eu deux |
| 2 | La réponse est juste, mais regardez le nombre de tokens |
| 3 | L'agent redemande sans fin le même outil |

Pour chacune : lisez le code, trouvez la cause, proposez la correction. On en discute ensemble.

La question peut aussi se passer sur la ligne de commande, entre guillemets, après le nom du fichier.

## Solution

```bash
python solution/agent.py
```

Chaque énigme a son fichier corrigé à côté d'elle, dans `enigmes/` : `enigme1_solution.py`, `enigme2_solution.py` et `enigme3_solution.py`. Les lignes modifiées portent un commentaire `CORRECTION` qui explique ce qui a changé et pourquoi. Ils se lancent comme les énigmes :

```bash
python enigmes/enigme1_solution.py
```
