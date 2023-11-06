# TP 02: Services, Processus Signaux

> MEMO : 
> * droit 't' : le droit t sur les répertoire permet aux utilisateurs de pouvoir créer des fichiers, mais seul le propriétaire du dossier peut supprimer
> * systemctl status ssh : pour vérifier l'état d'un service

> SOURCES :

> * Comment Générer une Clé SSH Facilement (2023), [Hostinger](https://linux.developpez.com/formation_debian/ssh.html)

## 1 Secure Shell : SSH

### 1.1 Exercice : Connection ssh root (reprise fin tp-01)

Pour me connecter en tant que root à ma machine virtuelle depuis ma machine hôte, j'ai dû depuis ma VM modifier le fichier de configuration sshd_config et décommenter la ligne "PermitRootLogin" en changeant sa propriété qui était par défaut sur "prohibit-password" par "yes". Il existe différentes possibilités :

* `yes`,
* `prohibit-password` : possibilité de se connecter sans mot de passe (inconvénient d'un point de vu sécurité, mais connexion rapide),
* `forced-command-only` : connexion à partir d'une clé publique d'authentification (permet de taper une première fois le mot de passe, ensuite la clé privée de la machine hôte est enregistrée et l'utilisateur n'aura pas à retaper le mot de passe pour les prochaines connexions),
* `no`
  
### 1.2 Exercice : Authentification par clef / Génération de clefs

Pour générer une clé SSH sur ma machine locale, je peux utiliser la commande suivante :

`ssh-keygen -t rsa`

=> Output :

![image](https://github.com/QuentinBoulay/systeme_unix/assets/63411603/94ca8924-2ad8-4b65-ba79-14d03ac285ea)

Les fichiers sont dans le répertoire `"/~"`

Il est tout de même recommandé d'utiliser une passphrase afin de bénéficier de plus de sécurité. Il faudra donc la rentrer à chaque connexion.


### 1.3 Exercice : Authentification par clef / Connection serveur

Après avoir créé un fichier authorized_keys dans /.ssh :

`touch authorized_keys`

Je renseigne ma clé publique présente dans mon ssh_key.pub

Pour restreindre les droits de lecture/écriture/exécution au propriétaire du fichier, nous utilisons :

`chmod 700 authorized_keys`

> Propriétaire : 7 / Groupe : 0 / Autres : 0

  
### 1.4 Exercice : Authentification par clef : depuis la machine hôte

Pour me connecter depuis ma machine hôte en envoyant ma clé privée : 

`ssh -i ssh_key root@10.20.0.48`
  
### 1.5 Exercice : Sécurisez

Pour sécuriser l'accès à ma machine via ssh pour root par clé seulement, j'ai remplacé l'option "PermitRootLogin yes" par "PermitRootLogin prohibit-password" pour ne plus avoir à rentrer le mot de passe lors d'une connexion.

Ensuite, j'arrive bien à me connecter avec la clé privée, sans rentrer de mot de passe :

![image](https://github.com/QuentinBoulay/systeme_unix/assets/63411603/3f08fb71-8b0a-480f-9ac3-ae88a73ca4c8)

Cette procédure permet d'éviter les attaques de type brute-force ssh. C'est-à-dire :  les tentatives de connexions SSH effectuant une succession d'essais pour découvrir un couple utilisateur/mot de passe valide afin de prendre le contrôle de la machine.

Les autres techniques permettant à l'administrateur du serveur de se protéger de ce type d'attaque sont :

* changement de port dans le fichier sshd_config (car certains robots tentent de se connecter que sur le port par défaut). Mais les attaquants peuvent tester tous les ports accessibles afin de détecter sur quel port le service SSH est accessible.
* limiter le nombre de tentatives d'authentification par connexion en changeant le paramètre `NumberOfPasswordPrompts` (dans le sshd_config). La connexion sera fermée automatiquement après un certain nombre d'échecs définis. 
* configuration du pare-feu afin de limiter l'accès à certaines adresses avec le principe de liste blanche et liste noire.
    * une liste noire de machine ou de réseaux empêche l'accès au service et permet de réduire le nombre d'attaques provenant de réseaux connus (il faut connaître l'adresse des machines à bloquer en amont)
    * une liste blanche comprend les adresses des machines et réseaux autorisés à accéder au service (l'accès est inderdit aux autres). C'est une solution très efficace mais qui n'est pas applicable dans toutes les situations

> SOURCES :

> * [Limiter les attaques par brute-force sur le service SSH](https://blog.garamotte.net/posts/2018/01/07/fr-limit-brute-force-attacks-on-the-ssh-service.html)


## 2 Processus

### 2.1 Exercice : Etude des processus UNIX

1. `TIME` : fait référence au temps CPU cumulé, utilisateur plus système. Le format d'affichage est normalement "MMM:SS", mais peut être déplacé vers la droite si des processus ont cumulés plus de 999 minutes de temps CPU.

Pour voir tous les processus : `ps -e`

![image](https://github.com/QuentinBoulay/systeme_unix/assets/63411603/12c68d0c-bf01-4039-99bc-487c211c9efc)


* Le premier processus lancé après le démarrage du système est `systemd` car il dispose d'un PID égal à 1.

* Le processus qui utilise le plus la mémoire du processeur actuellement est `top`, en faisant :

`top`

=> Output :

![image](https://github.com/QuentinBoulay/systeme_unix/assets/63411603/09c2c848-7a23-4bcd-b9d8-e1cd911f4172)


* Connaître l'heure à laquelle ma machine a démarrée : 

`ps -eo pid,cmd,bsdstart `

=> Output : 13:33

![image](https://github.com/QuentinBoulay/systeme_unix/assets/63411603/cae3b0f6-4b89-40c8-bf36-227d998ce9cb)

Après quelques recherches sur internet, j'ai vu qu'il existait une autre commande pour connaître l'heure de démarrage de notre serveur :

`uptime`

![image](https://github.com/QuentinBoulay/systeme_unix/assets/63411603/4f1d2c82-0ae4-45fa-b286-ff7ef85e1730)


* Pour connaître le nombre approximatif de processus créés depuis le démarrage de ma machine j'ai utilisé la commande suivante :

`ps -e --sort pid`

=> Output :

![image](https://github.com/QuentinBoulay/systeme_unix/assets/63411603/2d6374ee-b091-4baa-a505-c51ff26c6118)

2. Pour voir le processus père d'un processus, nous utilisons les arguments de la commande ps (permet d'indiquer des colonnes de sorties individuelles) :

`ps -eo user,pid,ppid,%cpu,%mem,stat,cmd`

![image](https://github.com/QuentinBoulay/systeme_unix/assets/63411603/7a5d0e57-8894-4b12-81c2-564f8166b9cf)

Pour voir la liste ordonnée de tous les processus ancêtres de la commande ps en cours d'exécution, j'ai utilisé la commande :

`ps -eo pid,ppid,cmd --sort ppid`

=> Output :

![image](https://github.com/QuentinBoulay/systeme_unix/assets/63411603/ebf03fdb-d5bc-47a4-b1b3-3675a4c413fe)

3. Connaître le package de la commande pstree :

`apt search pstree`

=> Output :
![image](https://github.com/QuentinBoulay/systeme_unix/assets/63411603/9539976f-e885-446f-a1b3-76865d06efb7)

Puis, installer `psmisc` pour utiliser la commande `pstree` :

![image](https://github.com/QuentinBoulay/systeme_unix/assets/63411603/ffeeb2d4-87c7-4493-b77e-b4b889a0d506)

Pour afficher un arbre des processus :

`pstree`

=> Output :

![image](https://github.com/QuentinBoulay/systeme_unix/assets/63411603/3e42e01d-ad19-43d2-9d1e-ac8c0f4ebcda)

4. Afficher les informations des processus mais en raffraichissant périodiquement l'affichage :

`top`

=> Output :

![image](https://github.com/QuentinBoulay/systeme_unix/assets/63411603/75e51946-6dba-45cd-829d-4483ff087f05)

* Pour afficher un résumer à l'aide de top, il faut utiliser la touche "h" lorsque la commande est lancée.

=> Output :

![image](https://github.com/QuentinBoulay/systeme_unix/assets/63411603/6e318766-ce64-44b6-b21a-64aa904daa71)

Pour changer la couleur du rendu top : 'z'
Ensuite, il faut que je navigue dans les colonnes, jusqu'à la colonne RES (je peux identifier la colonne courante grace à 'x'). Voici la liste des processus triée par occupation mémoire :

![image](https://github.com/QuentinBoulay/systeme_unix/assets/63411603/7454286b-7db2-4f4a-9803-26205ec29572)

* Pour changer de colonne de tri, j'utilise les chevrons "<" et ">"

* Le processus le plus gourmand est 'top'. C'est le premier processus de la colonne %CPU. Il correspond à la commande qui est actuellement lancée.

![image](https://github.com/QuentinBoulay/systeme_unix/assets/63411603/26af4361-5bed-47c9-bfa6-d9468200dfa9)

* J'ai installé `htop` avec `apt install` :
`apt install htop`

* Lancement de la commande `htop` :

![image](https://github.com/QuentinBoulay/systeme_unix/assets/63411603/d39fc66b-1ace-46e8-9bf1-2be36d72879b)

L'avantage de `htop` est qu'il fournit une interface plus pratique et lisible, notamment avec l'utilisation de la souris.


## 3 Exercice 2 : Arrêt d’un processus

![image](https://github.com/QuentinBoulay/systeme_unix/assets/63411603/efddb7f8-234f-45b5-a06c-4e647a8da489)

* **Commande jobs :**
La commande jobs est utilisée pour lister les jobs qui sont en cours d'exécution ou suspendus dans le terminal courant. Chaque job est associé à un numéro de job, qui peut être utilisé pour manipuler le job avec les commandes fg et bg.

* **Commande fg :**
La commande fg (foreground) permet de ramener un job suspendu ou en arrière-plan au premier plan. Ainsi, le job reprend son exécution et occupe le terminal jusqu'à son achèvement ou jusqu'à ce qu'il soit suspendu à nouveau. Vous pouvez spécifier le job que vous souhaitez ramener au premier plan en utilisant son numéro de job, comme ceci : fg %1 (où 1 est le numéro du job).

* **Commande bg :**
La commande bg (background) est utilisée pour continuer l'exécution d'un job suspendu en arrière-plan, libérant ainsi le terminal pour d'autres utilisations. Comme avec fg, vous pouvez spécifier le job que vous souhaitez placer en arrière-plan en utilisant son numéro de job, comme ceci : bg %1.

Utilisation de `ps` et `kill` :

![image](https://github.com/QuentinBoulay/systeme_unix/assets/63411603/847940a5-7335-4a82-95d4-a8a15e6b2888)

* **Script date.sh :**

Il est conçu pour afficher l'heure actuelle toutes les secondes.

La commande `sleep 1` fait en sorte que le script se pause pour une seconde avant de répéter la boucle.
`echo -n ’date ’` va imprimer le mot "date" suivi d'un espace, sans passer à la ligne grâce à l'option `-n`.
`date +%T` va imprimer l'heure actuelle au format HH:MM:SS.
La combinaison de ces commandes fera en sorte que le script imprime "date" suivi de l'heure actuelle chaque seconde, sans passer à une nouvelle ligne.


* **Script date-toto.sh :**

Il est conçu pour afficher une heure qui est 5 heures avant l'heure actuelle, toutes les secondes.

Tout comme dans le script précédent, sleep 1 fait une pause d'une seconde.
`echo -n ’toto ’` va imprimer le mot "toto" suivi d'un espace, sans passer à la ligne.

`date --date ’5 hour ago’ +%T` va calculer et imprimer l'heure qui était 5 heures avant l'heure actuelle, au format HH:MM:SS.
La combinaison de ces commandes fera en sorte que le script imprime "toto" suivi de cette heure recalculée chaque seconde, sans passer à une nouvelle ligne.

## 4 Exercice 3 : les tubes

1. `cat` permet de concaténer des fichiers et les afficher sur la sortie standard,
2. `tee` permet de lire depuis l'entrée standard et écrire sur la sortie standard et dans les fichiers.

La différence c'est que `tee` va aller écrire sur la sortie standard sans pour autant afficher son résultat à l'utilisateur, comme cat. `Cat`sert uniquement pour l'affichage.

* `$ ls | cat :`

   * `ls` : Cette commande liste le contenu du répertoire courant.
   * `| (pipe) `: Ceci prend la sortie de la commande ls et la passe comme entrée à la commande suivante, cat.
   * `cat `: Cette commande affiche le contenu qu'elle reçoit en entrée. Donc ici, elle affiche la sortie de ls.


* `$ ls -l | cat > liste :`

   * `ls -l` : Cette commande liste le contenu du répertoire courant en format long, qui inclut des détails comme les permissions, le nombre de liens, le propriétaire, le groupe, la taille, et l'heure de la dernière modification.
   * `| (pipe)` : Ceci passe la sortie de ls -l à cat.
   * `cat` : Cette commande affiche le contenu qu'elle reçoit en entrée.
   * `> `: Ceci redirige la sortie de cat vers un fichier appelé liste, créant le fichier s'il n'existe pas ou l'écrasant s'il existe.


* `$ ls -l | tee liste :`

   * `ls -l` : Comme avant, cette commande liste le contenu du répertoire courant en format long.
   * `| (pipe)` : Ceci passe la sortie de ls -l à tee.
   * `tee` : Cette commande est utile pour afficher la sortie à la fois à l'écran et dans un fichier. Ici, elle écrit la sortie de ls -l dans un fichier appelé liste tout en affichant également la sortie à l'écran.

* `$ ls -l | tee liste | wc -l :`

   * `ls -l `: Comme avant, cette commande liste le contenu du répertoire courant en format long.
   * `| (pipe)` : Ceci passe la sortie de ls -l à tee.
   * `tee` : Comme avant, tee écrit la sortie de ls -l dans un fichier appelé liste tout en affichant également la sortie à l'écran.
   * `| (pipe)` : Ceci passe la sortie de tee à wc.
   * `wc -l` : La commande wc avec l'option -l compte le nombre de lignes dans son entrée. Donc ici, elle compte le nombre de lignes dans la sortie de tee, qui est également le nombre de lignes dans la sortie de ls -l.


## 5 Journal système rsyslog

* Le service rsyslog n'était pas installé sur ma machine, j'ai dû l'installer. Une fois installé, j'ai pu aller vérifier son PID qui était le '3121' :

![image](https://github.com/QuentinBoulay/systeme_unix/assets/63411603/d9c7da78-75e2-4dfb-9230-22069fc2f4c6)

Rsyslog écrit ses messages issus des services standards dans les fichiers auth, cronn, kern, mail, user et syslog :

![image](https://github.com/QuentinBoulay/systeme_unix/assets/63411603/12532073-7c0e-4e0e-afa3-4e5b922c6b45)

Voici le contenu de ces fichiers :

![image](https://github.com/QuentinBoulay/systeme_unix/assets/63411603/7951f40c-246c-4af2-a1a4-eeace7c4721f)

Et pour le kern.log :

![image](https://github.com/QuentinBoulay/systeme_unix/assets/63411603/773d2e55-4a7f-45eb-b748-6b6c5a7320cd)

* Le service cron est un démon qui permet de lancer des commandes différées

* La commande `tail -f` permet d'afficher en temp réel les lignes qui ont été ajoutées dans un fichier. Il n'y a pas de fichier `/var/log/messages` donc j'ai fais le test sur le fichier `syslog` :

![image](https://github.com/QuentinBoulay/systeme_unix/assets/63411603/0f02df33-058a-4539-8a92-6287526bc06f)




* A quoi sert le fichier `"/etc/logrotate.conf"` ?

Il permet de compresser les fichiers journaux présents dans `/var/log`.
IL fait deux opérations : rotation (archive le fichier de log sous un autre nom et supprime la plus ancienne archive) et compression (compresse le fichier de log avant de l'archiver).

* La sortie de la commande `dmesg` :

    * Le modèle de processeur linux + les modèles de cartes réseaux :

![image](https://github.com/QuentinBoulay/systeme_unix/assets/63411603/9ab85746-ded9-49d9-b22e-dbc6d4b01c9d)

![image](https://github.com/QuentinBoulay/systeme_unix/assets/63411603/84937689-46de-46e2-8dbb-a4f526acdb2c)












