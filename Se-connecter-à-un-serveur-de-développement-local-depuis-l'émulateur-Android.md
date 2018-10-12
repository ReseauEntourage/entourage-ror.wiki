Le code de l’app Android est disponible ici :  
https://github.com/ReseauEntourage/entourage-android

Il faut modifier deux fichiers pour compiler l'app et la connecter au serveur local :

Dans `gradle.properties`, quelques valeurs `undefined` doivent être remplacées, par exemple comme ceci :
```gradle.properties
entourageKeystorePassword=undefined
entourageAWSKey="entourageAWSKey"
entourageAWSSecret="entourageAWSSecret"

entourageMixpanelToken=undefined
entourageMixpanelTokenDebug="entourageMixpanelTokenDebug"
entourageMixpanelTokenPFP=undefined
entourageMixpanelTokenPFPDebug=undefined
entourageTestLogin="entourageTestLogin"
entourageTestPwd="entourageTestPwd"
```

et dans `app/build.gradle`, il faut modifier l’URL du serveur pour que ça se connecte à ton serveur local :
```build.gradle diff
// ...
android {
  // ...
  productFlavors {
    // ...
    entourage {
      // ...
      ext {
        // ...
        staging = [
          serverURL: "http://10.0.2.2:8080/api/v1/",
       // serverURL: "https://entourage-back-preprod.herokuapp.com/api/v1/",
// ...
```

Ensuite, sélectionner `entourageStagingDebug` dans l’onglet “Build Variants” sur le côté gauche d’Android Studio, et lancer l’app dans le simulateur.