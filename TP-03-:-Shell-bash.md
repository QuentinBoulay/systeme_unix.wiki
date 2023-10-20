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

1. 
![image](https://github.com/QuentinBoulay/systeme_unix/assets/63411603/30063add-d1f9-4080-a157-53171afd43a6)

2.
![image](https://github.com/QuentinBoulay/systeme_unix/assets/63411603/1ce024c0-968c-4053-99c6-0f4f77015112)

3.
![image](https://github.com/QuentinBoulay/systeme_unix/assets/63411603/3c168cf6-1061-47ff-84b1-ec9c4250a53b)

4.
![image](https://github.com/QuentinBoulay/systeme_unix/assets/63411603/5bcf8ccd-11af-419a-8bba-4fedcc434ef3)

5.
5.1 :
#!/bin/bash

`for user in `cut -d ':' -f 3 /etc/passwd`;`
        `do `
                `if [ $user -ge 100 ]; then`
                        `echo `cat /etc/passwd | cut -d ':' -f 1-3 /etc/passwd | grep $user`;`
                `fi`
`done`

5.2 :



