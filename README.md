# Assistant domotique en C

Programme en ligne de commande pour Linux. On lui écrit une phrase en français, par exemple « allume la lampe du salon ». Il reconnaît la pièce, l'appareil et l'action, puis envoie la commande correspondante à une carte électronique par liaison série.

Projet scolaire de 2022, réalisé à plusieurs. Il n'est plus développé.

## Ce que fait le code

- Reconnaît 4 pièces : cuisine, salon, chambre, salle de bain.
- Reconnaît 5 types d'appareils : lumière, température, volet, présence, humidité.
- Reconnaît 5 actions : allumer, éteindre, ouvrir, fermer, demander une mesure.
- Accepte plusieurs orthographes et fautes de frappe courantes.
- Redemande la pièce, l'appareil ou l'action quand la phrase n'est pas claire.
- Signale quand la pièce demandée n'a pas ce type de capteur.
- Configure le port `/dev/ttyACM0` à 9600 bauds avec `termios`.

## Schéma

![Une carte centrale reliée à un microcontrôleur, à des capteurs et à un volet](Diagram.drawio.png)

## Limites connues

- **Le fichier ne compile pas en l'état.** Quelques lignes d'une autre version sont restées après la fin de la fonction `main`. Les supprimer est nécessaire avant toute compilation.
- `envoyer_trame` et `lire_com` utilisent `sizeof` sur un pointeur : la taille envoyée ou lue est celle du pointeur, pas celle du message.
- Le port série est écrit en dur dans le code.
- Aucun test automatique. Le matériel d'origine n'a pas été retesté.

## Fichiers

| Fichier | Contenu |
|---|---|
| `code-projet` | Code source en C |
| `Diagram.drawio.png` | Schéma de l'installation |
| Fichier `.ods` | Exercice de tableur, sans lien avec ce projet |
