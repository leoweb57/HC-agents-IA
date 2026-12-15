# Formation Agents IA — travaux pratiques

Dépôt des exercices de la formation « Agents IA » (3 jours).
Chaque TP existe en **Python** et en **TypeScript** : choisissez votre langage.

## L'application : un agent pour un atelier

Pendant les trois jours, on construit le même agent, et il grandit à chaque TP.

**Le terrain.** Un petit atelier d'injection plastique, inventé pour la formation. Toutes ses données sont fictives et se trouvent dans [`data/`](data/README.md), communes aux deux langages :

- six machines : quatre presses à injecter (P1 à P4), une ligne d'assemblage (A1), une cellule de contrôle (C1) ;
- les ordres de fabrication (OF) de la semaine, de OF-2228 à OF-2235 ;
- les arrêts machine, avec leur cause et leur durée ;
- les contrôles qualité, rattachés aux OF.

Pour l'agent, « aujourd'hui » est le vendredi 13 mars 2026.

**L'utilisateur.** Un chef d'équipe qui pose des questions en français, par exemple :

> Pourquoi la presse 4 s'est-elle arrêtée ce matin, et où en est l'ordre de fabrication qui était en cours ?

**Ce que l'agent sait faire, TP après TP, au jour 1.**

| TP | Ce que l'agent sait faire en sortant | Ce qu'on y travaille |
|---|---|---|
| [TP 1](python/tp1-premiers-appels/README.md) | Rien encore : on constate que le modèle seul ne sait rien de l'atelier | L'appel à l'API, les tokens, la variabilité, les hallucinations |
| [TP 2](python/tp2-boucle-agentique/README.md) | Répondre sur la presse 4, en appelant deux outils | L'outil, l'appel d'outil, la boucle agentique, le coût d'un tour |
| [TP 3](python/tp3-patterns/README.md) | Faire le bilan de la semaine, de trois façons (code à lire) | Le raisonnement, ReAct, Plan-and-Execute, Reflection |
| [TP 4](python/tp4-agent-sdk/README.md) | Converser, tracer ses appels, agir avec accord, lire une procédure, dans une interface web | Les pièces d'un agent et l'Agent SDK |

Au jour 2, l'agent se branche sur un serveur MCP et travaille à plusieurs (version 2). Au jour 3, on le sécurise, on le trace et on l'évalue.

Chaque README de TP commence par deux parties : **Ce que vous construisez** (la fonctionnalité de l'agent) et **Ce que vous travaillez** (les notions du module, retrouvées dans le code).

## Organisation

```
.env           Votre clé API et le nom du modèle, lus par tous les TP
langfuse.env   Les réglages du Langfuse local du jour 3 (voir le TP 10)
data/          Données fictives de l'atelier, communes aux deux langages
python/        Les TP en Python
typescript/    Les TP en TypeScript
```

Chaque TP a son dossier numéroté, avec :

- `README.md` : l'énoncé, l'installation et les commandes
- `exercice/` : là où vous écrivez votre code
- `solution/` : une solution possible, à ouvrir quand vous le décidez

Chaque TP repart d'une page blanche. Pour réutiliser votre code d'un TP précédent, copiez-le depuis son dossier.

Les TP 8 à 12 (jour 3) sont du code complet, sans dossier `exercice/` : on le lance, on le lit, on regarde ce qu'il mesure.

Le dépôt est en lecture seule : clonez-le et travaillez en local.

## Avant de commencer

1. Cloner le dépôt

   ```bash
   git clone https://github.com/leoweb57/HC-agents-IA.git
   cd HC-agents-IA
   ```

2. Ouvrir le fichier `.env` à la racine et y mettre votre clé API Anthropic. Le nom du modèle s'y trouve aussi.

3. Aller dans le dossier de votre langage : [python/](python/README.md) ou [typescript/](typescript/README.md).

## Le fil rouge

Tous les TP portent sur le même cas : un atelier de production fictif, avec ses machines, ses ordres de fabrication, ses arrêts et ses contrôles qualité. Les données sont dans [data/](data/README.md). Elles sont inventées.

---

© 2026 Raphaël Léo — support de formation Human Coders.
