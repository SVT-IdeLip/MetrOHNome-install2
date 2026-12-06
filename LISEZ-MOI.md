# MétrOHNome : fabriquer l'APK (Android) et l'IPA (iPhone)

## APK Android, sans rien installer sur ton ordinateur
1. Crée un compte gratuit sur github.com, puis un nouveau dépôt (bouton « New repository »).
2. Dépose tout le contenu de ce dossier dans le dépôt (« Add file » > « Upload files »), y compris le dossier .github.
3. Ouvre l'onglet « Actions » : le travail « APK Android » démarre tout seul (5 à 10 minutes).
4. Quand il est vert, clique dessus, puis télécharge « MetrOHNome-apk » en bas de page : c'est un zip qui contient app-debug.apk.
5. Copie app-debug.apk sur le téléphone, ouvre-le et autorise l'installation depuis cette source.
(Pour le Play Store, il faudra un APK signé : à faire avec Android Studio, menu Build > Generate Signed Bundle.)

## IPA iPhone
Apple impose un Mac avec Xcode et un compte Apple Developer (99 $ par an). Aucune méthode ne contourne cela.
1. Sur le Mac : npm install, puis npx cap add ios, puis npx cap sync ios.
2. Dans ios/App/App/Info.plist, ajoute la clé NSMicrophoneUsageDescription avec le texte « Accorder l'instrument et écouter le tempo ».
3. npx cap open ios, choisis ton équipe de signature, puis Product > Archive > Distribute App pour obtenir l'IPA (TestFlight ou installation directe).
