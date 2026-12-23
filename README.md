# Hill Rush

Jeu de conduite 2D en français, en un seul fichier : `index.html`. Ouvre-le dans un navigateur, aucune installation ni connexion n'est nécessaire.

- **Téléphone** : frein à gauche, accélérateur à droite. Le jeu reste en paysage même si le téléphone est tenu en portrait.
- **Ordinateur** : flèches ou Q/D, Échap pour la pause, M pour couper le son.
- Lâche le gaz quand l'avant se lève, sinon tu te retournes. En l'air, accélérer fait basculer vers l'arrière et freiner vers l'avant.

En bas de l'écran, le tableau de bord montre le régime du moteur, la vitesse, la charge du turbo et les mètres restants avant l'arrivée (ou parcourus en Aventure).

## Les onglets

- **Coupes** : quatre pilotes (toi et trois adversaires), dans un monde tiré au sort parmi six mondes réservés aux courses. 1 étape de 700 m, 2 de 450 m, 3 de 300 m ou 4 de 200 m. Chaque étape rapporte 3, 2, 1 ou 0 points.
- **Aventure** : les quatre mondes sans fin.
- **Événements** : trois épreuves tirées chaque jour parmi neuf, avec trois étoiles chacune et un calendrier de récompenses par semaine.
- **Créatif** : un éditeur pour dessiner jusqu'à six pistes au doigt, les essayer et les partager avec un code.
- **Boutique** : cadeau et offres du jour, coffres et pièces. Tout se paie avec l'argent gagné en jouant.
- **Équipe** : bientôt disponible.

Avant chaque départ, le garage propose les quatorze véhicules. Ceux qui restent à acheter sont derrière un rideau transparent.

## Les pistes

Chaque monde assemble ses propres obstacles : murs, dunes, cassures, tremplins, falaises, bosses, marches, cuvettes, ravins, passerelles, îles suspendues, chemins à deux étages et grottes. Ils sont décrits dans `MODULES`, et le champ `mods` de chaque monde dit lesquels reviennent le plus souvent.

Coffres : bronze 3 h, argent 6 h, or 12 h, épique 24 h, légende 48 h. Dix médailles d'arrivée ouvrent le coffre rouge. Les défis du jour, les offres et les flammes repartent de zéro à minuit.

La progression est gardée dans le navigateur (localStorage, clé `hillrush.v1`).

Les réglages sont dans les tableaux `VEHICULES`, `MONDES`, `COUPES`, `FORMATS` et `AMELIOS` au début du script, puis `TYPES` (coffres), `QUOTIDIENS` (défis du jour), `EPREUVES` et `CALENDRIER` (événements), `RAYON` et `SACS` (boutique) et `NEWS` (actualités).
