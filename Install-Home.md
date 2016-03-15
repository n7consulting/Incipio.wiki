# Documentation

Cette documentation suppose que vous disposez d'un serveur sous Debian, des droits suffisants dessus et des connaissances suffisantes sur Linux.

### Installer Composer

Téléchargez l'archive de composer :
`curl -s https://getcomposer.org/installer | php`


Déplacez la dans le dossier des executables :
`mv composer.phar /usr/local/bin/composer`


Vérifiez que composer est bien installé :
`composer --version`


### Cloner Incipio

Si vous n'avez pas encore git d'installé sur votre serveur : `apt-get install git`

Placez vous à la racine de votre serveur web et clonez le dépôt d'incipio : `git clone https://github.com/N7-Consulting/Incipio.git`