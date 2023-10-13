# TP 01 : Installation Serveurs

> Mémo cours : 

> * 53 : DNS
> * 21 : FTP
> * 22 : SSH
> * 80 : HTTP
> * 443 : HTTPS
> * 8080 : ALTERNATIVE A 80
> * Transférer des fichier avec scp (ex : `scp file.txt login@machine:~/`)
> * Pour se déconnecter du ssh : logout ou CTRL+D

> SOURCES :

> * Chapitre 1. L'accès à distance par SSH, [Developpez.com](https://linux.developpez.com/formation_debian/ssh.html)

## 1. Installation Machine virtuelle

### 1.1 Debian et supports d’intallation

La distribution Debian stable, surnommée "bookworm" (version 12), a été sélectionnée pour ce TP. Il a été découvert que Debian maintient toujours trois éditions - stable, testing, et unstable. Les noms de ces éditions sont tirés des caractères du film Toy Story.

### 1.2 Récupération Installeur

Afin de récupérer l'ISO minimal requis pour l'installation, une navigation a été effectuée vers le miroir Debian à `ftp.lip6.fr/pub/linux/distributions/debian/`. Les placeholders dans l'URL fournie dans l'instruction ont été remplacés pour accéder au dossier hébergeant l'ISO minimal (`mini.iso`), qui pèse environ 62Mo.

[Download Link](https://ftp.lip6.fr/pub/linux/distributions/debian/dists/bookworm/main/installer-amd64/current/images/netboot/)

### 1.3  Lancement machine virtuelle

La machine virtuelle nommée "LicencePro2023" étant déjà créée, elle a été lancée et la configuration du mini.iso a été effectuée en déclenchant cette VM depuis une console de terminal avec la commande `Vbox LicencePro2023`.

### 1.4 Installation

Les directives de l'installateur ont été suivies comme mentionné dans l'instruction, avec la sélection des options "Expert Install", la configuration de la langue, de la région, et des locales, et l'établissement des partitions comme indiqué.
Mon espace de stockage est divisé en 4 partitions :

- / 10G : nom `’la racine’`, ext4, montage /,
- /tmp 4G : nom `’espace tempo’`, ext4, montage /tmp,
- /var/log 1G : nom `’les logs’`, ext4, montage /tmp,
- swap le reste : nom `”ma swap’`, partition d’echange / swap,

## 2. Post-Installation

### 2.1 configuration ssh

En se connectant comme root, SSH a été installé avec les commandes `apt search` et `apt install`.
* `apt search` : trouve et affiche les détails des packages de "ssh".
* `apt install` : installation de tous les packages et de la commande "ssh"

Savoir si ssh a bien été installé :

`dpkg -l ssh`

Pour voir si ssh fonctionne :

`systemctl status ssh`

On peut également vérifier la liste des processus en cours qui tournent sur ma machine et ensuite on tri sur le résultat :

`ps -aux | grep ssh`

Pour changer la configuration : se rendre dans le fichier : `/etc/ssh/sshd_config`
Et décommenter la ligne `PermitRootLogin`, ajouter `"yes"` et enlever `prohibit-password`. Ensuite, sauvegarder le fichier `:wq`.
Après modification du fichier de configuration serveur, il faut lui dire de relire son fichier de configuration : `/etc/init.d/ssh reload`
Pour connaître l'IP privée et publique de ma machine : `ip a`
Puis se connecter à soi-même : `ssh -A root@127.0.0.1`

### 2.2 connection

Connexion de ma machine hôte à ma machine virtuelle :
* **l'IP publique de ma machine virtuelle : 10.20.0.48**
* `ssh -A root@10.20.0.48`

### 2.3 Nombre de paquets

Le nombre de paquets installés a été vérifié avec la commande `dpkg -l | wc -l`

=> output : 329 paquets (les 9 paquets concerne ssh)

### 2.4 Space Usage

La commande `df -h` a révélé qu'un peu moins de 1 Go d'espace était consommé pour la racine (/).

=> Output :

![image](https://github.com/QuentinBoulay/systeme_unix/assets/63411603/26d0a100-144c-407a-9090-bc6b6168f0d3)

            

### 2.5  a indiquer dans le rendu et expliquer les commandes et le resultat obtenu

**Pour vérifier la locale actuelle :**

`echo $LANG`

=> Output : fr_FR.UTF-8


***


**Connaître le nom de la machine :**

`hostname`

=> Output : serveur


***


**Connaître le domaine de ma machine :**

`hostname -d`

=> Output : ufr-info-p6.jussieu.fr


***


**Vérification emplacement dépôts. On affiche seulement le contenu qui correspond à la regex suivante : ^#|^$**

`cat /etc/apt/sources.list | grep -v -E '^#|^$'`

=> Output : 

![image](https://github.com/QuentinBoulay/systeme_unix/assets/63411603/09b5ff2c-ab22-42c7-994f-d2e776b60ba4)


***


**On affiche le mot de passe hashé de tous les utilisateurs"**

`cat /etc/shadow | grep -vE ’:\*:|:!\*:’`

=> Output :

![image](https://github.com/QuentinBoulay/systeme_unix/assets/63411603/b3cda4ee-e0f9-4991-8217-e9d6fedc406e)


***


**Compte utilisateurs : **

`cat /etc/passwd | grep -vE ’nologin|sync’`

> login:mdp:uid:gid:desc:là_où_il_va_stocker_ses_donnees:son_shell

=> Output : 

![image](https://github.com/QuentinBoulay/systeme_unix/assets/63411603/b71844e9-8894-402b-949d-f8e454f83843)


***


**Affichage des tables de partitions des périphériques**

`fdisk -l`

=> Output : 

![image](https://github.com/QuentinBoulay/systeme_unix/assets/63411603/97a664a3-8255-4d52-8cd3-a75925b58872)


***


**Identique à -l mais avec plus de détails**

`fdisk -x`

=> Output : 

![image](https://github.com/QuentinBoulay/systeme_unix/assets/63411603/e9300c86-8ec9-4e59-8325-ae789c095554)


***


**Indique l'espace occupé par les systèmes de fichiers (affiche les tailles en puissances de 1024)**

`df -h`

## 3. aller plus loin

### 3.1 installation automatique

Preseed est un dispositif permettant de fournir des réponses automatiques aux interrogations posées durant l'installation, facilitant ainsi l'automatisation de l'installation de Debian.

> SOURCES : 

> * [Wiki Debian](https://wiki.debian.org/DebianInstaller/Preseed#:~:text=Preseeding%20provides%20a%20way%20to,not%20available%20during%20normal%20installations)


### 3.2 rescue mode

En cas d'oubli du mot de passe root, le redémarrage en mode single user (mode de récupération) et l'utilisation de la commande ``passwd`` permettent de réinitialiser le mot de passe root.

1. Redémarrer sa machine
2. Dans le GRUB, sélectionner son OS et appuyer sur `e`
3. Chercher la ligne qui commence par `linux` ou `linux16` et à la fin, ajouter : `rw init=/bin/bash`. Ensuite, appuyer sur `Ctrl + X`.
4. Une fois connecté, il faut monter le système de fichiers en lecture/écriture : `mount -o remount,rw /`
5. Utiliser la commande `passwd` pour changer le mot de passe root
6. Monter le système de fichier en lecture seule seulement
7. Redémarrer sa machine

> SOURCES :

> * [Reset Forgotten root password](https://www.tecmint.com/reset-forgotten-root-password-in-debian/)

### 3.3 redimentionnement partition

1. Sauvegarde des données :

    * La première étape cruciale est de sauvegarder toutes vos données importantes.

2. Utilisation d'un Live CD/USB :

    * Démarrez votre machine à partir d'un Live CD/USB, par exemple, Ubuntu Live CD, afin d'accéder aux outils requis sans monter la partition racine.

3. Démontage de la Partition :

    * Sous le système live, assurez-vous que la partition racine est démontée.

4. Suppression et Recréation de la Partition :

    * Ouvrez fdisk en utilisant la commande sudo fdisk /dev/sdX, où X représente la lettre de votre disque.
    * Supprimez la partition racine en prenant note des secteurs de début et de fin.
    * Recréez la partition en utilisant le même secteur de début, mais avec une nouvelle taille.

5. Redimensionnement du Système de Fichiers :

    * Utilisez resize2fs ou un autre outil pour redimensionner le système de fichiers selon la nouvelle taille de la partition.

> SOURCES :

> * [Redimensionnement de partition "/"](https://linuxconfig.org/how-to-resize-ext4-root-partition-live-without-umount)


