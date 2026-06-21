# Digital Soft — application Android

Ce dossier contient un projet Capacitor : il enveloppe l'application web
(`www/index.html`) dans une vraie application Android que vous pouvez
compiler en `.apk` depuis Android Studio.

## Étapes (sur votre machine, avec Node.js et Android Studio installés)

1. Placez-vous dans ce dossier puis installez les dépendances :
   ```bash
   npm install
   ```

2. Ajoutez la plateforme Android (génère le dossier `android/`) :
   ```bash
   npx cap add android
   ```

3. Synchronisez le contenu web vers le projet Android :
   ```bash
   npx cap sync android
   ```

4. Ouvrez le projet dans Android Studio :
   ```bash
   npx cap open android
   ```
   (ou ouvrez directement le dossier `android/` depuis Android Studio)

5. Dans Android Studio :
   - Laissez Gradle terminer la synchronisation (première fois : peut
     prendre plusieurs minutes).
   - Menu **Build → Build Bundle(s) / APK(s) → Build APK(s)**.
   - L'APK généré se trouve dans :
     `android/app/build/outputs/apk/debug/app-debug.apk`
   - C'est un APK de test (non signé pour le Play Store) que vous pouvez
     déjà installer sur un téléphone Android pour essai.

6. Pour une version "release" signée (à distribuer en dehors du Play
   Store, ou à publier dessus) :
   - **Build → Generate Signed Bundle / APK**
   - Créez une clé de signature (gardez-la précieusement : elle est
     nécessaire pour toute mise à jour future de l'application).
   - Choisissez APK, suivez l'assistant.

## Avant de compiler : configurez le serveur

L'application demande, au premier lancement, l'**adresse du serveur**
et la **clé API** (voir le dossier `digital-soft-backend`). Ces deux
informations sont saisies dans l'application elle-même (écran
"Paramètres serveur"), pas besoin de modifier le code — mais le serveur
doit déjà être déployé et accessible en HTTPS pour que ça fonctionne
sur un vrai téléphone (Android bloque les connexions HTTP non sécurisées
par défaut).

## Icône et nom de l'application

- Nom affiché : modifiable dans `capacitor.config.json` (`appName`).
- Icône : remplacez les images dans
  `android/app/src/main/res/mipmap-*/` après l'étape 2, ou utilisez
  l'outil `npx capacitor-assets generate` avec votre logo.

## Mises à jour ultérieures

Si vous modifiez `www/index.html` (nouveau module, correction...), il
suffit de relancer `npx cap sync android` puis de reconstruire l'APK
depuis Android Studio — pas besoin de refaire `cap add`.
