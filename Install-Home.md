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






### Installer PhantomJS

Pour générer les diagrammes des documents types, vous devez installer [PhantomJS](http://phantomjs.org). Sur votre serveur. (Vérifiez que bzip2 est bien installé avant de commencer ces étapes)

Téléchargez l'archive : `wget https://bitbucket.org/ariya/phantomjs/downloads/$PHANTOM_JS.tar.bz2` (avec $PHANTOM_JS, la version en cours)

Décompressez la : `sudo tar xvjf $PHANTOM_JS.tar.bz2`

Déplacez là vers un dossier partagé et créez un lien avec le dossier des binaires : `sudo mv $PHANTOM_JS /usr/local/share`
`sudo ln -sf /usr/local/share/$PHANTOM_JS/bin/phantomjs /usr/local/bin`

Verifiez que PhantomJS est bien installé : `phantomjs --version`


### Permettre l'upload de documents-types

Les documents types sont uploadés dans `/data/incipio/documents` Le lien dans le dossier /documents du répertoire /web n'est ensuite qu'un symlink. Il faut donc s'assurer que `/data/incipio/documents` est autorisé en écriture pour le serveur web.