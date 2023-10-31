# TP 03 : Shell bash

## 1. Pourquoi utiliser bash ?

## 2. Autres versions de shell

## 3. Shell ou Python ?

## 4. Les mauvais côtés des shell

## 5. Scripts

Au début de chaque script, il faut mettre en commentaire le chemin vers le programme qui exécutera notre script. Dans notre cas, nous récupérons le chemin de bash :

which bash

=> Output :

![image](https://github.com/QuentinBoulay/systeme_unix/assets/63411603/908f8520-e090-4801-a818-7f70659c9340)

Pour exécuter un script bash, il y a 2 possibilités. Si nous avons les drroits d'exécution et de lecture sur le fichier, nous pouvons faire appel à l'exécutable directement avec :

`./nomscript`

Sinon, nous pouvons utiliser la commande `bash` :

`bash nomdufichieir.sh `



## 6. Paramètres

## 7. Instructions

## 8. Les tests

### 8.1 Test de fichiers
### 8.2 Tests de chaines
### 8.3 Tests binaires


## Exercices

# TP3

1. Le premier code est un script Bash qui affiche des informations sur les paramètres passés en ligne de commande. Il affiche le nombre de paramètres, le nom du script, le troisième paramètre et la liste complète des paramètres.
    
    ```bash
    #!/bin/bash
    
    echo 'Bonjour, vous avez rentré' $# 'paramètres'
    echo 'Le nom du script est ' $0
    echo 'Le 3ème paramètre est ' $3
    echo 'Voici la liste des paramètres ' $@
    ```
    
2. Le deuxième code est un script Bash qui vérifie si deux paramètres ont été passés en ligne de commande. S'ils ont été passés, les deux paramètres sont concaténés et affichés. Sinon, un message d'erreur est affiché et le script se termine.
    
    ```bash
    #!/bin/bash
    
    if [ $# -ne 2 ] ;then
    echo "Il faut que tu rentres deux paramètres"
    exit
    else
    concat=$1' '$2
    echo $concat
    fi
    ```
    
3. Le troisième code est un script Bash qui vérifie si un paramètre a été passé en ligne de commande. S'il a été passé, il vérifie si le paramètre est un fichier ordinaire ou un répertoire. Ensuite, il vérifie si le fichier est accessible en lecture, écriture et exécution par l'utilisateur root. Selon les résultats, des messages appropriés sont affichés.
    
    ```bash
    #!/bin/bash
    
    if [ $# -ne 1 ]
    then
            echo "Il faut que tu rentres un paramètre"
            exit
    else
            flag=0
            if [ -f $1 ] ;
            then
                    echo "Le fichier "$1" est un fichier ordinaire"
            elif [ -d $1 ] ;
            then
                    echo "Le fichier "$1" est un répertoire"
            fi
            if [ -r $1 ] ;
            then
                    echo $1" est accessible par root en lecture"
                    flag=1
            fi
            if [ -w $1 ] ;
            then
                    echo $1" est accessible par root en écriture"
                    flag=1
            fi
            if [ -x $1 ] ;
            then
                    echo $1" est accessible par root en exécution"
                    flag=1
            fi
            if [ $flag -ne 1 ] ;
            then 
                    echo $flag
                    echo $1" n'est pas accessible en lecture, écriture et exécution"
            fi
    fi
    ```
    
4. Le quatrième code est un script Bash qui vérifie si un paramètre représentant un répertoire a été passé en ligne de commande. S'il a été passé, il affiche la liste des fichiers et des répertoires contenus dans ce répertoire.
    
    ```bash
    #!/bin/bash
    
    if [ $# -ne 1 ]
    then
            echo "Il faut que tu rentres un paramètre"
            exit
    else
    
            if [ -d $1 ] ;
            then
                    echo "##### fichier dans "$1
                    for file in `ls $1/*`
                    do
                            if [ -f $file ]
                            then
                                    echo $file
                            fi
                    done
    
                    echo "##### répertoires dans "$1
                    for rep in `ls -d $1/*`
                    do
                            if [ -d $rep ]
                            then
                                    echo $rep
                            fi
                    done
            else
                    echo "Tu dois renseigner un répertoire"
            fi 
    
    fi
    ```
    
5. Le cinquième code est un script Bash qui affiche les informations des utilisateurs dont l'UID est supérieur ou égal à 100 en se basant sur le fichier /etc/passwd.
    
    ```bash
    #!/bin/bash
    
    for user in `cut -d ':' -f 3 /etc/passwd`;
            do 
                    if [ $user -ge 100 ]; then
                            echo `cat /etc/passwd | cut -d ':' -f 1-3 /etc/passwd | grep $user`;
                    fi
    done
    ```
    
6. Le sixième code est un script Bash similaire au cinquième code, mais utilise la commande `awk` pour filtrer et afficher les informations des utilisateurs dont l'UID est supérieur ou égal à 100.
    
    ```bash
    #!/bin/bash
    
    for user in `awk -F: '$3 > 100 {print $3":"$1}' /etc/passwd`;
            do echo $user;
    done
    ```
    
7. Le septième code est un script Bash qui prend un argument en ligne de commande (nom d'utilisateur ou UID) et affiche l'UID de l'utilisateur correspondant en se basant sur le fichier /etc/passwd.
    
    ```bash
    #!/bin/bash
    
    if [ $# -ne 1 ] ;then
            echo "Il faut que tu rentres au moins un argument (login ou UID)"
            exit
    else
            arg=$1
            for user in `awk -F: 'arg==$1 || arg==$3 {print $3}' /etc/passwd`;
                    do
                            echo $user
                    done
    fi
    ```
    
8. Le huitième code est un script Bash qui vérifie si l'utilisateur exécutant le script est root. S'il l'est, il vérifie si un argument a été passé en ligne de commande. S'il a été passé, il vérifie si l'utilisateur existe dans le fichier /etc/passwd. Si l'utilisateur n'existe pas, il vérifie s'il a un répertoire dans /home. Selon les résultats, des messages appropriés sont affichés.
    
    ```bash
                                                
    #!/bin/bash
    if [ $USER == 'root' ] ;then
    
            if [ $# -ne 1 ] ;then
                    echo "Il faut que tu rentres au moins un argument (login ou UID)"
                    exit
            else
                    if [ `awk -F ':' -v arg=$1 '$1==arg || $3==arg {print $3}' /etc/passwd | wc -l` -ne 0 ]>
                            echo "Il existe"
                    else
                            echo "Il n'existe pas"
                            if [ `ls /home | grep $1 | wc -l` -eq 0 ] ;then
                                    echo "Il n'a pas de répertoire"
                                    read -p "Entrez le nom: " nom
                                    read -p "Entrez le prénom: " prenom
                                    read -p "Entrez son uid: " uid
                                    read -p "Entrez son gid: " gid
                                    read -p "Entrez un commentaire : " commentaire 
                                    useradd $1 -m -g $gid -u $uid 
    
                            else
                                    echo "Il a un répertoire"
                            fi
                    fi
            fi
    else
            echo "Tu n'es pas root"
    
    fi
    ```
    
9. Le neuvième code est un script Bash qui vérifie si un répertoire a été passé en ligne de commande. S'il a été passé, il affiche la liste des fichiers contenus dans ce répertoire et demande à l'utilisateur s'il souhaite les visualiser.
    
    ```bash
    #!/bin/bash
    
    if [ $# -ne 1 ]
    then
            echo "Il faut que tu rentres un paramètre"
            exit
    else
    
            if [ -d $1 ] ;
            then
                    for file in `ls $1/*`
                    do
                            if [ -f $file ]
                            then
                                    echo $(file $file)
                                    read -p "Voulez vous visualiser le fichier "$file" ? (y/n) " reponse
    
                                    if [ $reponse == 'y' ] ;then
                                            echo $(more $file)
                                    else
                                            continue
                                    fi
                            fi
                    done
            else
                    echo "Tu dois renseigner un répertoire"
            fi 
    
    fi
    ```
    
10. Le dixième code est un script Bash qui demande à l'utilisateur de saisir une note. En fonction de la note saisie, il affiche un message correspondant à une échelle de notation spécifique. Il continue à demander des notes jusqu'à ce que l'utilisateur saisisse "q" pour quitter.
    
    ```bash
    #!/bin/bash
    
    echo "Rentre une note : "
    read note
    
    while [ $note != "q" ]
    do
    
            if [ $note -gt 16 ] && [ $note -le 20 ] ;then
                    echo "Très bien"
            elif [ $note -gt 14 ] && [ $note -le 16 ] ;then
                    echo "Bien"
            elif [ $note -gt 12 ] && [ $note -le 14 ] ;then
                    echo "Assez bien"
            elif [ $note -gt 10 ] && [ $note -le 12 ] ;then
                    echo "Moyen"
            elif [ $note -gt 20 ] || [ $note -lt 0 ] ;then
                    echo "La note ne rentre pas dans le système de notation de 0 à 20"
            else
                    echo "Insuffisant"
            fi
            echo "Rentre une note : "
            read note
    done
    ```


