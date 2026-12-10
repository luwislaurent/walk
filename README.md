# WALK — NEVER FINISHED

Een fotografisch archief van dagelijkse wandelingen door Gent, gemaakt voor de minor Webdesign aan LUCA School of Arts, Visual Design.

## Lokaal bekijken

Start in deze map een statische server met `python3 -m http.server 3000` en open `http://localhost:3000`. De pagina’s laden JSON en JavaScript-modules via HTTP.

## Publiceren via GitHub Pages

Plaats de inhoud van deze map, inclusief `.nojekyll`, in de hoofdmap van een GitHub-repository. Kies bij **Settings → Pages → Build and deployment** voor **Deploy from a branch**, selecteer je branch en **/ (root)**. Alle paden zijn relatief en werken ook op een project-URL onder een repositorynaam.

## Archief uitbreiden

- Zet foto’s in `assets/images/` en voeg per foto een record toe aan `data/observations.json`. Gebruik een unieke numerieke ID als tekst, het pad vanaf de hoofdmap, titel, datum (`YYYY-MM-DD`), lokale tijd (`HH:mm`), plaatsnaam, breedte en hoogte als positieve getallen, GPS-coördinaten en een observatie. Voeg desgewenst `alt` toe voor een beeldbeschrijving. Met `"image": null` blijft het tijdelijke grijze vlak zichtbaar.
- De galerijen en de ruimtelijke editie lezen dezelfde fotogegevens. Tijd bepaalt de positie in editie 05. GPS bepaalt de positie in editie 06. De kaart bevat uitsnedes van Gent centrum, met routeberekening over de beschikbare OSM-straten. Voor wandelingen buiten die uitsnede kun je de cartografie in `data/gent.json` uitbreiden.
- Voeg voor een volgende editie een HTML-bestand in `edities/` en een record met overeenkomende ID in `data/editions.json` toe. Voeg indien nodig een illustratie toe in `js/main.js`. De homepage en processpagina nemen de editie automatisch op.
- Vervang bij oplevering de voorbeelddatums, beeldtitels, teksten, tijden en posities door de gegevens van de eigen foto’s.

## Bronnen

- Anton is lokaal opgenomen onder de SIL Open Font License. Zie `assets/fonts/OFL-Anton.txt`.
- Three.js is lokaal opgenomen onder de MIT License. Zie `js/LICENSE-three.txt`.
- Kaartgegevens © [OpenStreetMap-bijdragers](https://www.openstreetmap.org/copyright), ODbL. De kaart gebruikt een vereenvoudigde vectoruitsnede van Gent met straten, gebouwen en waterlopen uit OpenStreetMap.
