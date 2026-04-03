Thermo22 est un projet de développement ESP32 pour utiliser un capteur DHT22 afin de mesurer afficher et archiver en Mqtt la température et l'humidité.

Le code OTA a du etre ajouté car:
- Le processeur initial utilisé étant un Esp32-wroom32 Espdev, la partie Comm série et régulateur de voltage restant activé en mode DeepSleep, la durée d'une unique batterie 18650 est de 3 jours alors que mon espérance est de 7 jours.
- Je suis donc passé a des essais avec un ESP32-wroom32 nu et la programmation avec un adapteur a été très facile cependant....
- Le montage du ESP32-wroom32 nu rendra la ré insertion impossible sur le socket de programmation et mon passé m'indique qu'il sera certainement nécessaire de retoucher le code , aussi:
- Le code OTA a du etre ajouté avec toutes les entraves qu'impose le fonctionnement en DeepSleep de cxette application. Le code et la procédure pour le OTA se sont inspirés de la méthode Visual Studio C VSC , avec frame Arduino donnée ici :  Installatio de ElegantOTA :https://docs.elegantota.pro/getting-started/installation. La version v20260403 du code est fonctionnelle avec cette configuration.

- Le fichier HTML daus le dossier src de GitHub 

1. 🔍 Cherche si ESP32 est en ligne
1. 📡 Quand il répond → envoyer stayOn=true afin de stopper le DeepSleep
1. ⏳ Attendre 10 secondes
1. 🚀 Lancer la mise à jour OTA

- Il est alors possibe de pointer firmware.bin qui est dans:  /home/grelot/program/Thermo22/.pio/build/  eesp32dev/firmware.bin  

Et la dernière version compilée sera téléchargée OTA Over The Air et démarrée dans le ESP32. Ceci évite d'avoir a le démonter pour le replacer dans le socket de programmation, ce qui est impossible une fois soudé.
 