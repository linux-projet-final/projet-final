<img width="714" height="342" alt="Capture d’écran 2026-11-26 à 15 29 38" src="https://github.com/user-attachments/assets/98e33072-f8bb-450b-aaf7-1552124cfc1d" />
<img width="421" height="72" alt="Capture d’écran 2026-11-26 à 15 27 09" src="https://github.com/user-attachments/assets/4ab6bac3-52e9-450c-84b2-970941bec7d1" />
# Projet Final - 18/12

## Brief du projet
Le projet est une requête à notre bien aimé et dévoué professeur M. le grand et l'unique Abdellaoui Léo (développeur paladium, nations glory et ami de Julien Guichon 28 ans).

La requête étant la suivante: 
Ramener FuzeIII (Julien Guichon 28 ans) à l'école (l'école ECE, dans laquelle nous étudions(travaillons)).


## Installation du site
Pour installer le site sur un serveur neuf, il faut suivre les étapes suivantes: 

Prérequis-Installer docker: 
```
sudo apt update && sudo apt install -y git docker.io curl
sudo usermod -aG docker $USER && newgrp docker
```


I- Cloner le dêpot et accéder au projet: 
```git clone https://github.com/linux-projet-final/projet-final.git
cd projet-final
```
  Vérification : avec cette commande, il doit apparaitre "-rwxr-xr-x" devant "deploy.sh" et "stats.sh"
```ls -l scripts/   ```

II- configurer le nom de domaine local:

```echo "127.0.0.1 ramenez-julien-guichon.test" | sudo tee -a /etc/hosts```
  
  Vérification : la dernière ligne doit etre "127.0.0.1 ramenez-julien-guichon.test"

```tail -n 1 /etc/hosts```

III- déployer le site avec deploy.sh:

```./scripts/deploy.sh```

IV- Simuler une requête et vérifier stats.sh:

```curl -s http://<votre-equipe>.test:8081 | head -n 10```

  pour afficher le compteur de requête: 

```./scripts/stats.sh```


## Répartition des tâches:

Maxence s'est occupé de développer le serveur et les scripts.

Manech s'est occupé de la partie github, rulesets et de l'automatisation du workflow

<img width="714" height="342" alt="Capture d’écran 2026-11-26 à 15 29 38" src="https://github.com/user-attachments/assets/1c953e5c-f6a3-479d-977b-a623b2e7aef6" />
<img width="421" height="72" alt="Capture d’écran 2026-11-26 à 15 27 09" src="https://github.com/user-attachments/assets/d0c448eb-bff7-4d44-ad57-c2f7788b4871" />
<img width="1174" height="1560" alt="IMG_0444" src="https://github.com/user-attachments/assets/8cbc1955-18b6-410f-8f96-ae46671fdc42" />



