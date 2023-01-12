ionic cordova build android --prod --release

keytool -genkey -v -keystore dr3.0.keystore -alias DondeReciclo3 -keyalg RSA -keysize 2048 -validity 10000

jarsigner -verbose -sigalg SHA1withRSA -digestalg SHA1 -keystore dr3.0.keystore app-release-unsigned.apk DondeReciclo3

zipalign -v 4 app-release-unsigned.apk DondeReciclo3.0.1.apk

# iOS

## Versiones de este procedimiento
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
3. `sudo npm install`  
4. `ionic info`  
5. `ionic cordova build ios --prod`  

