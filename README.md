# Le Plan de Dieu

Animations interactives sur la Bible, en pages web autonomes et en application Android.

## Pages (dossier `web/`)

- `index.html` : accueil.
- `genealogie.html` : généalogie animée de Jésus depuis Adam, avec les ramifications des personnages clés de l'Ancien Testament.
- `plan.html` : « Le fil du plan de Dieu », réseau des liens de sang, alliances et protagonistes de l'Ancien au Nouveau Testament.
- `tabernacle.html` : plan détaillé du tabernacle de Moïse, objets interactifs et visites animées.
- `sanctuaires3d.html` : le tabernacle et le Temple de Salomon en 3D, avec visites guidées.
- `confidentialite.html` : politique de confidentialité de l'application.

Tout est hors ligne : three.js (`web/lib/`, licence MIT) et les polices Cinzel et Source Sans 3 (`web/fonts/`, licence OFL) sont inclus.

## Application Android (dossier `app/`)

Une WebView qui affiche le dossier `web/`. GitHub Actions la compile à chaque envoi sur `main`. Pour la publier sur le Play Store, voir [PLAY_STORE.md](PLAY_STORE.md) ; les images de la fiche sont dans `store/`.
