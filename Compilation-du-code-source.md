Le code source de jTomtom est téléchargeable. Vous pouvez aussi le récupérer via Github à l’adresse `git@github.com:Marthym/jtomtom.git`

## Librairies externe
Pour écrire jTomtom j’ai utilisé des librairies qui ne sont pas fournie avec le source mais que vous pouvez trouvé dans la jar de jTomtom ou télécharger sur le site de leurs éditeurs :

* log4j : Librairie de log → http://logging.apache.org/log4j/
* iso9660 & sabre : Librairies utilisé pour générer les ISO → http://jiic.berlios.de/
Ces trois librairies sont obligatoire pour pouvoir compiler le source de jTomtom. Il faut donc les inclure dans le classpath du projet.

## Version de Java
jTomtom utilise des objets introduit en version 6 de Java, il est donc nécessaire de compiler avec cette version de java.

## Mavenization
Le projet est maintenant sous Maven, les infos ci-dessus ne sont donc plus nécessaires. A noter que les librairies initiale de iso9660 & sabre n'étant pas dispo sur les repo Maven je suis passé par des reprises de [StephenC](https://github.com/stephenc/java-iso-tools)