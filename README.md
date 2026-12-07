# Journal R : projet Android (APK)

Ce dossier contient une application Android qui affiche votre journal de trade.
Vos trades restent enregistres sur le telephone, dans l'application.

## Option A : avec un ordinateur et Android Studio
1. Installez Android Studio (gratuit).
2. Ouvrez ce dossier (File > Open).
3. Attendez la fin de la synchronisation Gradle.
4. Menu Build > Build App Bundle(s) / APK(s) > Build APK(s).
5. Le fichier est dans app/build/outputs/apk/debug/app-debug.apk.
6. Copiez-le sur le telephone et ouvrez-le (autorisez l'installation depuis cette source).

## Option B : sans rien installer, avec GitHub
1. Creez un compte et un depot sur github.com.
2. Envoyez tout le contenu de ce dossier dans le depot, dossier .github compris.
3. Onglet Actions > "Construire l'APK" > Run workflow.
4. Quand c'est vert, ouvrez l'execution et telechargez "journal-r-apk" (un zip contenant app-debug.apk).

Limites : l'APK est signe avec une cle de test, suffisante pour un usage personnel.
L'export CSV n'existe pas dans l'application Android. Si vous desinstallez l'application
ou effacez ses donnees, les trades sont perdus.
