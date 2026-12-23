# Hill Rush

Jeu de conduite 2D en français, en un seul fichier : `index.html`. Ouvre-le dans un navigateur, aucune installation ni connexion n'est nécessaire.

- **Téléphone** : frein à gauche, accélérateur à droite. Le jeu reste en paysage même si le téléphone est tenu en portrait.
- **Ordinateur** : flèches ou Q/D, Échap pour la pause, M pour couper le son.
- En l'air, accélérer fait basculer vers l'arrière et freiner vers l'avant.

## Les onglets

- **Coupes** : quatre pilotes (toi et trois adversaires), dans un monde tiré au sort parmi six mondes réservés aux courses. 1 étape de 1000 m, 2 de 500 m, 3 de 300 m ou 4 de 200 m. Chaque étape rapporte 3, 2, 1 ou 0 points.
- **Aventure** : les quatre mondes sans fin.
- **Équipe, Événements, Créatif, Boutique** : onglets vides pour l'instant.

Coffres : bronze 3 h, argent 6 h, or 12 h, épique 24 h, légende 48 h. Dix médailles d'arrivée ouvrent le coffre rouge. Les défis du jour et les flammes repartent de zéro à minuit.

La progression est gardée dans le navigateur (localStorage, clé `hillrush.v1`).

Les réglages sont dans les tableaux `VEHICULES`, `MONDES`, `COUPES`, `FORMATS` et `AMELIOS` au début du script, puis `TYPES` (coffres), `QUOTIDIENS` (défis du jour) et `NEWS` (actualités).
