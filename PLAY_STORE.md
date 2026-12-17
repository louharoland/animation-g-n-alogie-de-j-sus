# Publier « Le Plan de Dieu » sur le Play Store

L'application Android affiche les pages du dossier `web/` dans une WebView. Tout fonctionne hors ligne. L'application ne demande aucune autorisation et ne collecte aucune donnée.

- Identifiant de l'application : `io.github.louharoland.plandedieu`. Il est **définitif** une fois la première version envoyée ; pour le changer, modifier `applicationId` dans `app/build.gradle` *avant* le premier envoi.
- Android 8.0 minimum (API 26), cible Android 16 (API 36).

## 1. Compiler

À chaque envoi sur `main`, GitHub Actions compile l'application (onglet **Actions**, workflow « Application Android »). Deux fichiers sont à télécharger en bas de la page de l'exécution, rubrique *Artifacts* :

- `apk-test-N` : un APK à installer directement sur un téléphone pour l'essayer (autoriser « sources inconnues ») ;
- `play-store-aab-N` : le paquet `.aab` à envoyer sur la Play Console.

Le numéro de version (`versionCode`) est le numéro de l'exécution GitHub : il augmente tout seul à chaque compilation.

## 2. Créer la clé de signature (une seule fois)

Google exige que le `.aab` soit signé avec une « clé d'importation ». Sur un ordinateur où Java est installé :

```
keytool -genkeypair -v -keystore upload.jks -alias upload -keyalg RSA -keysize 2048 -validity 10000
```

Gardez `upload.jks` et ses mots de passe en lieu sûr (gestionnaire de mots de passe), **jamais dans le dépôt**. En cas de perte, Google permet de réinitialiser la clé d'importation via le support de la Play Console.

Puis, sur GitHub : **Settings → Secrets and variables → Actions → New repository secret**, créer :

| Secret | Valeur |
|---|---|
| `UPLOAD_KEYSTORE_BASE64` | le contenu de `upload.jks` encodé en base64 (`base64 -w0 upload.jks` sous Linux, `base64 -i upload.jks` sous macOS, `[Convert]::ToBase64String([IO.File]::ReadAllBytes("upload.jks"))` sous PowerShell) |
| `UPLOAD_KEYSTORE_PASSWORD` | le mot de passe du fichier |
| `UPLOAD_KEY_ALIAS` | `upload` |
| `UPLOAD_KEY_PASSWORD` | le mot de passe de la clé (souvent le même) |

Relancez ensuite le workflow (**Actions → Application Android → Run workflow**) : le `.aab` produit est signé.

## 3. Play Console

1. Créer un compte développeur sur play.google.com/console (frais uniques de 25 $, vérification d'identité). Un compte personnel récent doit faire un **test fermé avec au moins 12 testeurs pendant 14 jours** avant de pouvoir publier en production.
2. **Créer une application** : nom « Le Plan de Dieu », langue par défaut Français, Application, Gratuite.
3. **Configurer l'application** (tableau de bord) :
   - Politique de confidentialité : `https://github.com/louharoland/animation-g-n-alogie-de-j-sus/blob/main/web/confidentialite.html` (ou l'adresse GitHub Pages si vous l'activez) ;
   - Accès à l'application : tout est accessible sans restriction ;
   - Annonces : non ;
   - Classification du contenu : questionnaire, catégorie « Référence, actualités ou éducation » ; pas de violence explicite, pas de contenu sexuel ;
   - Public cible : 13 ans et plus (ou tous âges si vous acceptez les règles « Familles ») ;
   - Sécurité des données : « Aucune donnée collectée ni partagée » ;
   - Catégorie : Livres et références (ou Éducation).
4. **Fiche du Play Store** : textes ci-dessous, et images du dossier `store/` :
   - icône : `store/icone-512.png` ;
   - image de présentation : `store/banniere-1024x500.png` ;
   - captures téléphone : `store/capture-1.png` à `capture-6.png` (1080 × 1920).
5. **Tests → Test fermé** : créer une version, importer le `.aab`, ajouter les testeurs (liste d'adresses e-mail), puis après 14 jours demander l'accès à la **Production**.

## Textes de la fiche

**Nom (30 caractères max.)** : Le Plan de Dieu – Bible en 3D

**Description courte (80 caractères max.)** :
Généalogie de Jésus, alliances, tabernacle et Temple de Salomon en 3D animés.

**Description complète** :

Parcourez la Bible comme jamais : quatre animations interactives, de la Genèse aux Évangiles.

• La généalogie de Jésus : 61 générations d'Adam à Bethléem, d'après Matthieu 1 et Luc 3, avec les grandes branches de l'Ancien Testament et les femmes de la lignée.

• Le fil du plan de Dieu : 80 personnages et peuples reliés par les liens de sang, les mariages, les alliances, les rencontres et les accomplissements, en 12 étapes racontées.

• Le tabernacle de Moïse : un plan à l'échelle, 14 objets à toucher (arche, chandelier, autel…) et trois visites animées, dont le Jour des Expiations.

• Le tabernacle et le Temple de Salomon en 3D : deux maquettes à faire tourner, vue en coupe, mode nuit avec la colonne de feu, et quatre visites guidées jusqu'au Saint des saints et au voile déchiré.

Chaque objet renvoie aux versets bibliques et à son sens dans le Nouveau Testament.

Sans publicité, sans compte, sans connexion Internet, aucune donnée collectée.
