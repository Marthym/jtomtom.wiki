## Installation
L’installation de jTomtom est particulièrement simple puisqu’il sujet de coller le fichier dans un répertoire et de lancer une commande. Néanmoins, jTomtom est écrit en Java et il est nécessaire d’avoir JRE d’installé sur sa machine pour que cela fonctionne.

### Installation de Java

jTomtom est développé avec Java 6, si vous ne l’avez pas encore d’installé ou si vous n’avez pas la dernière version, il vous faut installer des runtime Java. Il est conseillé d’utiliser la version libre de Java (OpenJDK) plutôt que la version Oracle de Java. Cependant, jTomtom est testé et fonctionne correctement avec les deux versions.

Sous Linux, la façon d’installé diffère selon la distribution, pour Ubuntu par exemple, il faut installer le paquet openjdk-6-jre :

``` sh
$ sudo apt-get install openjdk-6-jre
```

Je ne sais plus si OpenJDK est installé par defaut sur ubuntu mais si ce n’est pas le cas, OpenJDK se trouve dans les dépôts standard. Java Sun JRE lui par contre se trouve dans les dépôts partenaires, il faudra les activer pour voir sun-java6-jre apparaître.

Voilà, le plus difficile est fait.

### Lancement de jTomtom

Au démarrage, jTomtom recherche votre GPS, il faut donc que vous le connectiez à votre PC avant de démarrer jTomtom.

Une fois le GPS connecté, taper le ligne de commande suivant depuis le répertoire où vous avez mis le fichier jTomtom.jar :

``` sh
$ java -jar jTomtom.jar
```

## Compatibilité
Pour ce qui est du système d’exploitation, jTomtom étant écrit en Java, il est compatible, en théorie, avec n’importe quel système. Dans la pratique, il a été testé et validé sur 
**Windows**, **Linux** et **Mac OS X**.

Liste des GPS testé :

* OK Carminat Tomtom
* OK Tomtom GO 300
* OK Tomtom GO 510
* OK Tomtom GO 630
* OK Tomtom GO 720
* OK Tomtom GO 730T
* OK Tomtom GO 750 Live
* OK Tomtom GO 910
* OK Tomtom GO 920
* OK Tomtom GO 930T
* OK Tomtom GO 950 Live
* OK Tomtom ONE IQ Routes Edition
* OK Tomtom ONE New Edition (v2)
* OK Tomtom ONE New Edition (v3)
* OK Tomtom ONE XL
* OK Tomtom XL Live IQ Routes Edition
* OK Tomtom Rider II Edition v2
* OK Tomtom Start 2

Si votre GPS ne se trouve pas dans la liste, contactez moi via le Tracker du projet

**Les modèles Tomtom 100x et Via ne sont pour l’instant pas supporté !** <br/>
En effet, ces modèles ne sont pas reconnu de la même façon que les autres modèles de Tomtom par le système. Je travaille à intégrer le support de ces modèles mais pour l’instant je ne dispose pas d’assez d’informations pour le faire. Si vous en avez, je vous invite (supplie) à me contacter.

