# TP 02: Services, Processus Signaux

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

`Generating public/private rsa key pair.
Enter file in which to save the key (/users/Etu4/1011394/.ssh/id_rsa): ssh_key.txt
Enter passphrase (empty for no passphrase): 
Enter same passphrase again: 
Your identification has been saved in ssh_key.txt
Your public key has been saved in ssh_key.txt.pub
The key fingerprint is:
SHA256:O1jvYaET8s5ciE/l/7ZohPmXZOYBtXnNVbfC8GjhlKY 1011394@ppti-24-308-24
The key's randomart image is:
+---[RSA 3072]----+
|           +.   +|
|          oo* . +|
|          o+ = =o|
|         E. . + +|
|      . S oo . . |
|       * Oo.. =  |
|      o O *o = o |
|       * * oo.=  |
|        = ..o+o. |
+----[SHA256]-----+`

Les fichiers sont dans le répertoire `"/~"`

Il est tout de même recommandé d'utiliser une passphrase afin de bénéficier de plus de sécurité. Il faudra donc la rentrer à chaque connexion.


### 1.3 Exercice : Authentification par clef / Connection serveur

Après avoir créé un fichier authorized_keys dans /.ssh :

`touch authorized_keys`

Je renseigne ma clé publique présente dans mon ssh_key.txt.pub

Pour restreindre les droits de lecture/écriture/exécution au propriétaire du fichier, nous utilisons :

`chmod 700 authorized_keys`

> Propriétaire : 7 / Groupe : 0 / Autres : 0



  
### 1.4 Exercice : Authentification par clef : depuis la machine hôte
  
### 1.5 Exercice : Sécurisez

## 2 Processus

### 2.1 Exercice : Etude des processus UNIX

`TIME` : fait référence au temps CPU cumulé, utilisateur plus système. Le format d'affichage est normalement "MMM:SS", mais peut être déplacé vers la droite si des processus ont cumulés plus de 999 minutes de temps CPU.

Pour voir tous les processus : `ps -e`

* Le premier processus lancé après le démarrage du système est `systemd` car il dispose d'un PID égal à 1.

Pour voir les processus en fonction de la consommation du processeur :

* Le processus qui utilise le plus la mémoire du processeur : `systemd`

Connaître l'heure à laquelle ma machine a démarrée : 

`ps -eo pid,cmd,bsdstart `

=> Output : 13:44


## 3 Exercice 2 : Arrêt d’un processus

## 4 Exercice 3 : les tubes

## 5 Journal système rsyslog
