# TP 1 — Premiers appels à l'API

**Durée : 30 minutes.** Jour 1, après le module 1.

## Ce que vous construisez

Pas encore d'agent : un premier programme qui interroge le modèle, puis le même appel répété cinq fois.

En sortant du TP, vous avez constaté le point de départ de l'application : **le modèle seul ne sait rien de l'atelier**. À la question « Pourquoi la presse 4 s'est-elle arrêtée ce matin ? », il dit qu'il ne sait pas, ou il invente. Tout le reste de la journée consiste à lui donner accès aux données.

Vous repartez aussi avec un environnement qui fonctionne : clé API, dépendances, premier appel réussi.

## Ce que vous travaillez (module 1)

- **L'appel à l'API** : un modèle, une limite de tokens en sortie, une liste de messages. Rien d'autre n'est envoyé.
- **Les tokens** : ce que le modèle lit et écrit, et ce que vous payez, en entrée et en sortie.
- **La variabilité** : deux essais du même prompt ne donnent pas la même réponse.
- **La boîte fermée** : le modèle ne connaît que ses données d'entraînement. Il ignore votre atelier et la date du jour.
- **Les hallucinations** : quand il ne sait pas, un modèle peut produire une réponse plausible et fausse.

Vous écrivez dans `exercice/`. Une solution est dans `solution/`.

## Installation

1. Mettre votre clé API dans le fichier `.env` à la racine du dépôt.
2. Dans ce dossier, installer les dépendances :

   ```bash
   pip install -r requirements.txt
   ```

   Si pip refuse d'installer hors d'un environnement virtuel, créez-en un d'abord :
   `python -m venv .venv` puis `source .venv/bin/activate` (Windows : `.venv\Scripts\activate`).

Toutes les commandes se lancent depuis ce dossier.

## Étape 1 — Un premier appel (15 min)

Complétez `exercice/appel.py` pour :

1. créer le client Anthropic ;
2. envoyer le prompt `PROMPT` au modèle ;
3. afficher le texte de la réponse ;
4. afficher le nombre de tokens en entrée et en sortie.

```bash
python exercice/appel.py
```

Repères :

- la méthode à appeler est `client.messages.create(...)` ;
- elle exige trois paramètres : `model`, `max_tokens`, `messages` ;
- prévoyez large pour `max_tokens` (1000) : le modèle peut raisonner avant de répondre, et ce raisonnement compte dans la limite. Trop bas, la réponse arrive coupée, ou vide ;
- la réponse contient une liste de blocs dans `content` ; le texte est dans les blocs dont le `type` vaut `"text"` ;
- la consommation est dans `usage.input_tokens` et `usage.output_tokens`.

Si l'appel répond, votre environnement est bon. Une erreur d'authentification signifie que la clé dans `.env` est absente ou incorrecte.

## Étape 2 — Comparer (15 min)

Complétez `exercice/variabilite.py` pour envoyer **cinq fois** le même prompt et afficher les cinq réponses l'une sous l'autre.

Faites-le avec les deux prompts fournis dans le fichier :

- `PROMPT_OUVERT` : une demande où plusieurs réponses sont valables ;
- `PROMPT_ATELIER` : une question dont la réponse est dans les données de l'atelier, que le modèle n'a pas.

```bash
python exercice/variabilite.py
```

Notez ce que vous observez :

- Les cinq réponses au prompt ouvert sont-elles identiques ?
- Que répond le modèle à la question sur l'atelier ? Invente-t-il, ou dit-il qu'il ne sait pas ? Est-ce pareil aux cinq essais ?

## Pour aller plus loin

- Relancez `variabilite` plusieurs fois. L'API Claude récente n'expose plus le réglage `temperature` vu en cours : ici, la variabilité se constate, elle ne se règle pas.
- Changez de modèle dans `.env` et comparez les réponses et la consommation.
- Ajoutez un paramètre `system` pour donner un rôle au modèle, et regardez ce que ça change.

## Solution

```bash
python solution/appel.py
python solution/variabilite.py
```
