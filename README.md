# KARBAL Drive

Simulation de conduite top-down jouable hors ligne : roule dans une ville, récupère des colis, client VIP ou pièces rares, livre-les et gagne des GNF pour acheter des voitures de luxe.

## Jouer

- En ligne : https://abdoulkarimbalde722-jpg.github.io/karbal-drive/
- Hors ligne : une fois la page ouverte, le jeu est mis en cache par le service worker et fonctionne sans réseau. Il s'installe aussi comme application (PWA) : « Ajouter à l'écran d'accueil » sur Android ou iPhone.
- Contrôles : boutons ◀ ▶ pour tourner et FREIN pour ralentir (ou flèches gauche/droite et bas/espace au clavier).
- Missions variées : Colis, Client VIP (×1,6) et Pièce rare (×1,35), avec un marqueur doré, une flèche de navigation et une distance en mètres.
- Garage : 8 voitures de luxe à acheter et choisir (de 120 000 à 1 900 000 GNF). L'argent, les voitures achetées, la voiture choisie et le son sont sauvegardés sur l'appareil (localStorage).
- Son optionnel : moteur et jingles générés en WebAudio, aucun fichier audio externe. Bouton SON/MUET en haut à droite.

## Voitures

Modèles génériques dessinés en code (aucun logo de marque) : Faucon GT (coupé or de départ), Souverain 900, Prestige L, Éclipse GT, Kaiser X (SUV), Monarque V12, Aurore S (hypercar violette), Onyx Noir (hypercar noire).

## Technique

- Canvas 2D pur, aucune dépendance réseau ni CDN : tout le jeu tient dans `index.html`.
- Voitures pré-rendues en images, zoom caméra qui varie avec la vitesse, phares, feux de carrefour, passages piétons, circulation.
- Style noir et or KARBAL, pensé mobile d'abord, `prefers-reduced-motion` respecté.
- Fichiers : `index.html`, `manifest.json`, `sw.js`, `icon-192.png`, `icon-512.png`.

créé par KARBAL AI
