# Cahier de Tontine

Application Android pour les responsables de tontine. Elle fonctionne entièrement hors ligne.

- Cahier des cotisations : une ligne par membre, une colonne par tour.
- Tour en cours, bénéficiaire, caisse du tour, retards et total encaissé.
- Import des anciens cahiers Excel (.xlsx), CSV ou Word (.docx), avec reconnaissance automatique des colonnes.
- Export pour Excel, sauvegarde et restauration des données.

## Structure

```
cahier-tontine/
├── app/
│   ├── build.gradle                     configuration Android (sn.tontine.cahier, Android 7+)
│   └── src/main/
│       ├── AndroidManifest.xml
│       ├── assets/index.html            toute l'application (interface + lecteurs Excel/Word/CSV)
│       ├── java/sn/tontine/cahier/
│       │   └── MainActivity.java        fenêtre Android, choix de fichier, enregistrement
│       └── res/                         icône et nom de l'application
├── .github/workflows/build-apk.yml      compile l'APK automatiquement sur GitHub
├── build.gradle, settings.gradle, gradle.properties
└── gradlew, gradlew.bat, gradle/wrapper/  Gradle 8.7
```

## Obtenir l'APK

### Option 1 : sur GitHub, sans rien installer

1. Créez un compte sur github.com, puis un nouveau dépôt (repository).
2. Envoyez-y tout le contenu de ce dossier (bouton « Add file » puis « Upload files », en gardant les sous-dossiers, y compris `.github`).
3. Ouvrez l'onglet **Actions** : la compilation « Construire l'APK » démarre seule et dure environ 3 minutes.
4. Ouvrez la compilation terminée, téléchargez **CahierTontine-apk** et décompressez-le : vous obtenez `CahierTontine.apk`.

### Option 2 : avec Android Studio

1. Ouvrez ce dossier dans Android Studio et laissez-le synchroniser.
2. Menu **Build** puis **Build APK(s)**.
3. L'APK se trouve dans `app/build/outputs/apk/debug/app-debug.apk`.

## Installer sur le téléphone

1. Copiez `CahierTontine.apk` sur le téléphone (WhatsApp vers soi-même, câble ou Google Drive).
2. Ouvrez le fichier et autorisez « Installer des applications inconnues » quand Android le demande.
3. L'icône « Cahier de Tontine » apparaît sur l'écran d'accueil.

Cet APK est une version de test (« debug »), installable directement. Pour le publier sur le Play Store, il faudra une version signée (`Build` puis `Generate Signed Bundle / APK` dans Android Studio).

## Sur ordinateur

Le fichier `app/src/main/assets/index.html` s'ouvre aussi tel quel dans Chrome ou Edge, sans connexion.

## Données

Les données restent dans le téléphone, dans le stockage de l'application. Elles sont effacées si l'application est désinstallée : utilisez **Sauvegarder** régulièrement et gardez le fichier `.json` en lieu sûr. Pour le récupérer, utilisez **Restaurer une sauvegarde**.

## Modifier l'application

Toute l'interface est dans `app/src/main/assets/index.html` (HTML, CSS et JavaScript, sans bibliothèque externe). Après une modification, recompilez avec l'option 1 ou 2.
