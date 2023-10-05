# TP 01 : Installation Serveurs

## 1. Installation Machine virtuelle

### 1.1 Debian et supports d’intallation

La distribution Debian stable, surnommée "bookworm" (version 12), a été sélectionnée pour ce TP. Il a été découvert que Debian maintient toujours trois éditions - stable, testing, et unstable. Les noms de ces éditions sont tirés des caractères du film Toy Story.

### 1.2 Récupération Installeur

Afin de récupérer l'ISO minimal requis pour l'installation, une navigation a été effectuée vers le miroir Debian à `ftp.lip6.fr/pub/linux/distributions/debian/`. Les placeholders dans l'URL fournie dans l'instruction ont été remplacés pour accéder au dossier hébergeant l'ISO minimal (`mini.iso`), qui pèse environ 62Mo.

[Download Link](https://ftp.lip6.fr/pub/linux/distributions/debian/dists/bookworm/main/installer-amd64/current/images/netboot/)

### 1.3  Lancement machine virtuelle

La machine virtuelle nommée "LicencePro2023" étant déjà créée, elle a été lancée et la configuration du mini.iso a été effectuée en déclenchant cette VM depuis une console de terminal avec la commande `Vbox LicencePro2023`.

### 1.4 Installation

Les directives de l'installateur ont été suivies comme mentionné dans l'instruction, avec la sélection des options "Expert Install", la configuration de la langue, de la région, et des locales, et l'établissement des partitions comme indiqué. L'installation du système de base et du kernel a occupé un moment.

## 2. Post-Installation

### 2.1 configuration ssh

En se connectant comme root, SSH a été installé avec les commandes `apt search` et `apt install`. La configuration SSH a ensuite été modifiée pour autoriser les accès root distants avec un mot de passe.

### 2.2 connection

Une connexion à la machine virtuelle depuis la machine hôte a été établie, facilitant ainsi le copier-coller pour le rapport.

### 2.3 Nombre de paquets

Le nombre de paquets installés a été vérifié avec la commande `dpkg -l | wc -l`, confirmant que 320 paquets étaient installés.

### 2.4 Space Usage

La commande `df -h` a révélé qu'un peu moins de 1 Go d'espace était consommé pour la racine (/).

### 2.5  a indiquer dans le rendu et expliquer les commandes et le resultat obtenu

Les commandes fournies ont été exécutées et examinées pour afficher les détails système, tels que le nom de la machine, le domaine, et la localisation des dépôts.

## 3. aller plus loin

### 3.1 installation automatique

Preseed est un dispositif permettant de fournir des réponses automatiques aux interrogations posées durant l'installation, facilitant ainsi l'automatisation de l'installation de Debian.

### 3.2 rescue mode

En cas d'oubli du mot de passe root, le redémarrage en mode single user (mode de récupération) et l'utilisation de la commande `passwd` permettent de réinitialiser le mot de passe root.

### 3.3 redimentionnement partition

Pour redimensionner la partition racine sans réinstallation, un outil tel que GParted peut être employé. Il est conseillé d'effectuer une sauvegarde des données avant le redimensionnement.
