ionic cordova build android --prod --release

keytool -genkey -v -keystore dr3.0.keystore -alias DondeReciclo3 -keyalg RSA -keysize 2048 -validity 10000

jarsigner -verbose -sigalg SHA1withRSA -digestalg SHA1 -keystore dr3.0.keystore app-release-unsigned.apk DondeReciclo3

zipalign -v 4 app-release-unsigned.apk DondeReciclo3.0.1.apk

#iOS
## Versiones de este procedimiento
Ionic CLI 6.18.1

`sudo npm install -g @angular/cli`
`sudo npm install -g @ionic/cli`
`npm install`
`ionic info`
`ionic cordova build ios --prod`

