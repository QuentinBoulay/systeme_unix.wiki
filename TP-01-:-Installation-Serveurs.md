# TP 01 : Installation de Serveurs sur Linux Debian via VirtualBox

## 1. Installation Machine Virtuelle

### 1.1 Debian et supports d’installation

Nous avons choisi la distribution Debian stable, nommée "bookworm" (version 12), pour ce TP. J'ai appris que Debian a toujours trois versions - stable, testing, et unstable. Les noms de ces versions sont inspirés des personnages du film Toy Story.

### 1.2 Récupération Installeur

Pour obtenir l'ISO minimal nécessaire à l'installation, j'ai navigué vers le mirroir Debian à `ftp.lip6.fr/pub/linux/distributions/debian/`. J'ai remplacé les placeholders dans l'URL donnée dans l'énoncé pour atteindre le dossier contenant l'ISO minimal (`mini.iso`), qui est d'environ 62Mo.

`(https://ftp.lip6.fr/pub/linux/distributions/debian/dists/bookworm/main/installer-amd64/current/images/netboot/)`

### 1.3 Lancement machine virtuelle
La machine virtuelle "LicencePro2023" existait déjà, je l'ai donc lancée et procédé à la configuration de la mini.iso en démarrant cette VM depuis une console de terminal en utilisant la commande `Vbox LicencePro2023`.

### 1.4 Installation
J'ai suivi les étapes de l'installeur comme indiqué dans l'énoncé, en choisissant les options "Expert Install", configurant la langue, la géographie, et les locales, et en créant des partitions comme spécifié. L'installation du système de base et du kernel a pris un certain temps.

## 2. Post-Installation

### 2.1 Configuration SSH
Connecté en tant que root, j'ai installé SSH en utilisant les commandes `apt search` et `apt install`. J'ai ensuite modifié la configuration SSH pour permettre les connexions root distantes avec un mot de passe.

### 2.2 Connexion
J'ai pu me connecter à la machine virtuelle depuis ma machine hôte, ce qui a facilité le copier-coller pour mon rapport.

### 2.3 Nombre de paquets
J'ai vérifié le nombre de paquets installés avec la commande `dpkg -l | wc -l` et confirmé que 320 paquets étaient installés.

### 2.4 Utilisation de l'espace
La commande `df -h` a montré que moins de 1 Go d'espace était utilisé pour la racine (/).

### 2.5 Analyse des commandes
J'ai exécuté et analysé les commandes fournies pour afficher les informations système, telles que le nom de la machine, le domaine, et l'emplacement des dépôts.

## 3. Aller Plus Loin

### 3.1 Installation Automatique (Preseed)
Preseed est un mécanisme qui permet de répondre automatiquement aux questions posées pendant le processus d'installation, ce qui permet d'automatiser l'installation de Debian.

### 3.2 Mode de secours
Si vous oubliez votre mot de passe root, vous pouvez redémarrer en mode single user (mode de secours) et utiliser la commande `passwd` pour changer le mot de passe root.

### 3.3 Redimensionnement de partition
Pour redimensionner la partition racine sans réinstaller, on peut utiliser un outil comme GParted. Il est recommandé de faire une sauvegarde des données avant de procéder au redimensionnement.
