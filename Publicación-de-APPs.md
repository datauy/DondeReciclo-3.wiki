ionic cordova build android --prod --release

keytool -genkey -v -keystore dr3.0.keystore -alias DondeReciclo3 -keyalg RSA -keysize 2048 -validity 10000

jarsigner -verbose -sigalg SHA1withRSA -digestalg SHA1 -keystore dr3.0.keystore app-release-unsigned.apk DondeReciclo3

zipalign -v 4 app-release-unsigned.apk DondeReciclo3.0.1.apk

# iOS

## Prerequisitos
* Node JS v14.18.3
* Xcode
* Xcode Command Line Tools (`xcode-select --install`)
* Archivo de configuración de Firebase en carpeta raíz (GoogleService-Info.plist)

## Versiones de este procedimiento

Ionic:

   Ionic CLI                     : 6.20.6 (/usr/local/lib/node_modules/@ionic/cli)
   Ionic Framework               : @ionic/angular 5.6.4
   @angular-devkit/build-angular : 0.803.29
   @angular-devkit/schematics    : 8.3.29
   @angular/cli                  : 8.3.29
   @ionic/angular-toolkit        : 2.3.3

Cordova:

   Cordova CLI       : 11.0.0
   Cordova Platforms : none
   Cordova Plugins   : no whitelisted plugins (0 plugins total)

Utility:

   cordova-res (update available: 0.15.4) : 0.15.1
   native-run (update available: 1.7.1)   : 1.0.0

System:

   ios-deploy : 1.10.0
   ios-sim    : 8.0.2
   NodeJS     : v14.18.3 (/Users/danielcarranza/.nvm/versions/node/v14.18.3/bin/node)
   npm        : 6.14.15
   OS         : macOS Monterey
   Xcode      : Xcode 14.2 Build version 14C18

> **Ionic**:  
>    * Ionic CLI                     : 6.20.6 (/usr/local/lib/node_modules/@ionic/cli)  
>    * Ionic Framework               : not installed  
>    * @angular-devkit/build-angular : not installed  
>    * @angular-devkit/schematics    : not installed  
>    * @angular/cli                  : not installed  
>    * @ionic/angular-toolkit        : not installed  

> **Cordova**:  
>    * Cordova CLI       : 11.0.0  
>    * Cordova Platforms : none  
>    * Cordova Plugins   : no whitelisted plugins (0 plugins total)  

> **Utility**:  
>    * cordova-res (update available: 0.15.4) : 0.15.1  
>    * native-run (update available: 1.7.1)   : 1.0.0  

> **System**:  
>    * ios-deploy : 1.10.0  
>    * ios-sim    : ios-sim/9.0.0 darwin-x64 node-v16.13.2  
>    * NodeJS     : v16.13.2 (/usr/local/bin/node)  
>    * npm        : 8.19.2  
>    * OS         : macOS Monterey  
>    * Xcode      : Xcode 14.2 Build version 14C18  

## Comandos  
1. `sudo npm install -g @angular/cli`  
2. `sudo npm install -g @ionic/cli`  
3. `npm install`  
4. `ionic info`  
5. `pod install` (en la carpeta platforms/iOS)
6. Firmas en Xcode (App y Pods)
7. Revisar target de versión iOs de Pods y poner en 11
8. sudo gem install cocoapods
9. cd platforms/ios && pod repo update && pod install
10. sudo cordova prepare ios
11. `ionic cordova build ios --prod`

