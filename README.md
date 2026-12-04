
# TP : Configuration et utilisation de VNC et noVNC

## Informations générales

- Établissement : École Supérieure Polytechnique de Dakar
- Département : Génie Informatique
- Formation : L3 GLSI-A
- Matière : Services Réseaux Avancés
- Enseignant : Dr GUEYE
- Étudiant : Mohamadou Lamine DIOUF
- Année académique : 2026/2027

## Introduction

Dans ce TP, nous allons mettre en place un système de contrôle à distance d'une machine Linux à l'aide de VNC et de noVNC. Nous allons également utiliser SSH pour sécuriser les connexions.

## Environnement de travail

Pour réaliser ce TP, nous avons utilisé :

- Une machine physique sous Windows 10.
- Une machine virtuelle sous Ubuntu 26.04.1 LTS.
- Oracle VirtualBox.
- TigerVNC comme serveur et client VNC.
- XFCE comme environnement de bureau distant.
- Microsoft Edge pour accéder à noVNC.

La machine Ubuntu possède l'adresse IP 192.168.56.101 et la machine Windows l'adresse IP 192.168.56.1 sur le réseau Host-Only.

# Partie 1 : Installation et configuration de VNC

## 1. Vérification de la machine serveur

Avant de commencer, nous avons vérifié les informations de notre machine Ubuntu ainsi que sa configuration réseau.

![Vérification du serveur](captures/VNC/01-verification-serveur-ubuntu.png)

## 2. Mise à jour du système

Nous avons mis à jour notre système avec les commandes suivantes :

```bash
sudo apt update
sudo apt upgrade -y
```

![Mise à jour du système](captures/VNC/02-mise-a-jour-ubuntu.png)

## 3. Installation de TigerVNC

```bash
sudo apt install tigervnc-standalone-server -y
```

TigerVNC va nous permettre d'accéder à notre machine Ubuntu à distance.

![Installation de TigerVNC](captures/VNC/03-installation-tigervnc.png)

## 4. Installation de XFCE

Nous avons installé XFCE comme environnement graphique pour notre bureau distant.

```bash
sudo apt install xfce4 xfce4-goodies -y
```

![Installation de XFCE](captures/VNC/04-installation-xfce.png)

## 5. Initialisation du serveur VNC

```bash
vncserver :2
```

Lors du premier lancement, nous avons défini un mot de passe VNC.

Nous avons utilisé :2 au lieu de :1 car ce dernier était déjà occupé. Le port utilisé est donc 5902.

![Initialisation du serveur VNC](captures/VNC/05-initialisation-serveur-vnc.png)

## 6. Configuration du fichier xstartup

Nous avons modifié le fichier xstartup pour permettre le lancement de XFCE.

Nous avons également installé dbus-x11 pour résoudre un problème rencontré lors du démarrage.

```bash
sudo apt install dbus-x11 -y
nano ~/.config/tigervnc/xstartup
```

Contenu du fichier :

```bash
#!/bin/bash
unset SESSION_MANAGER
unset DBUS_SESSION_BUS_ADDRESS
unset WAYLAND_DISPLAY
unset WAYLAND_SOCKET
export XDG_SESSION_TYPE=x11
export GDK_BACKEND=x11
setxkbmap -layout us -variant ''
exec dbus-launch --exit-with-session startxfce4
```

Puis nous avons donné les droits d'exécution au fichier.

```bash
chmod +x ~/.config/tigervnc/xstartup
```

![Configuration du fichier xstartup](captures/VNC/06-configuration-xstartup.png)

## 7. Lancement du serveur VNC

Nous avons lancé le serveur VNC de manière à pouvoir y accéder depuis Windows.

```bash
vncserver :2 -localhost no -SecurityTypes TLSVnc -interface 192.168.56.101 -xstartup ~/.config/tigervnc/xstartup
```

![Activation du serveur VNC](captures/VNC/07-activation-vnc-distant.png)

# Partie 2 : Connexion depuis la machine cliente

## 1. Connexion avec TigerVNC Viewer

Sur Windows, nous avons utilisé TigerVNC Viewer et saisi l'adresse suivante :

```
192.168.56.101:2
```

Après avoir entré notre mot de passe VNC, nous avons obtenu le bureau distant d'Ubuntu.

![Connexion depuis Windows](captures/VNC/08-connexion-vnc-depuis-windows.png)

## 2. Test du contrôle à distance

Pour vérifier que la connexion fonctionnait correctement, nous avons ouvert le terminal du bureau distant, exécuté quelques commandes et créé un fichier.

```bash
whoami
hostname
echo $DISPLAY
touch ~/test-vnc.txt
ls -l ~/test-vnc.txt
```

![Test du contrôle à distance](captures/VNC/09-test-controle-a-distance-vnc.png)

# Partie 3 : Sécurisation de VNC avec SSH

## 1. Configuration de l'écoute locale

Nous avons arrêté le serveur VNC puis nous l'avons relancé en limitant son accès à la machine locale.

```bash
vncserver -kill :2
vncserver :2 -localhost yes -SecurityTypes VncAuth -xstartup ~/.config/tigervnc/xstartup
```

Nous avons vérifié le port d'écoute du serveur.

```bash
sudo ss -lntp | grep 5902
```

![Écoute locale de VNC](captures/VNC/10-vnc-ecoute-locale.png)

## 2. Création du tunnel SSH

Depuis PowerShell sur Windows, nous avons exécuté :

```powershell
ssh -L 5902:localhost:5902 mld@192.168.56.101
```

Le tunnel SSH permet de chiffrer les données échangées entre Windows et Ubuntu.

![Création du tunnel SSH](captures/VNC/11-creation-tunnel-ssh-vnc.png)

## 3. Connexion VNC via SSH

Dans TigerVNC Viewer, nous avons saisi :

```
localhost::5902
```

Nous avons réussi à accéder au bureau distant en passant par le tunnel SSH.

![Connexion VNC via SSH](captures/VNC/12-connexion-vnc-via-tunnel-ssh.png)

## 4. Vérification du tunnel

Pour vérifier que la connexion passait bien par SSH, nous avons fermé le tunnel.

Nous avons constaté que la connexion VNC s'était également interrompue.

![Vérification du tunnel](captures/VNC/13-verification-tunnel-ssh-vnc.png)

## 5. Vérification des journaux SSH

```bash
sudo journalctl -u ssh.service -n 20 --no-pager
```

Nous avons consulté les journaux afin de vérifier les connexions SSH effectuées depuis Windows.

![Journaux SSH](captures/VNC/14-verification-journaux-ssh.png)

# Partie 4 : Installation et utilisation de noVNC

## 1. Installation de noVNC

Nous avons téléchargé noVNC depuis GitHub.

```bash
sudo apt install git -y
cd /opt
sudo git clone https://github.com/novnc/noVNC.git
cd /opt/noVNC
```

![Installation de noVNC](captures/noVNC/15-installation-novnc.png)

## 2. Installation de Websockify

```bash
sudo apt install websockify -y
which websockify
dpkg -l websockify
```

Websockify permet au navigateur de communiquer avec le serveur VNC.

![Installation de Websockify](captures/noVNC/16-installation-websockify.png)

## 3. Lancement de noVNC

```bash
cd /opt/noVNC
./utils/novnc_proxy --vnc localhost:5902 --listen 192.168.56.101:6080
```

Le port utilisé par noVNC est 6080.

![Lancement de noVNC](captures/noVNC/17-lancement-novnc.png)

## 4. Accès à noVNC depuis Windows

Nous avons ouvert notre navigateur et saisi l'adresse suivante :

```
http://192.168.56.101:6080/vnc.html
```

![Interface web noVNC](captures/noVNC/18-interface-web-novnc.png)

Après avoir saisi le mot de passe VNC, nous avons obtenu le bureau distant directement dans le navigateur.

![Connexion au bureau distant](captures/noVNC/19-connexion-bureau-distant-novnc.png)

# Partie 5 : Sécurisation de noVNC

## 1. Configuration de l'écoute locale

Nous avons arrêté noVNC avec Ctrl+C avant de le relancer avec l'adresse locale 127.0.0.1.

```bash
./utils/novnc_proxy --vnc localhost:5902 --listen 127.0.0.1:6080
```

![Écoute locale de noVNC](captures/noVNC/20-novnc-ecoute-locale.png)

## 2. Création du tunnel SSH

Depuis Windows, nous avons créé un tunnel SSH pour accéder à noVNC.

```powershell
ssh -L 6080:127.0.0.1:6080 mld@192.168.56.101
```

![Création du tunnel SSH](captures/noVNC/21-creation-tunnel-ssh-novnc.png)

## 3. Connexion via le tunnel SSH

Dans le navigateur, nous avons utilisé l'adresse :

```
http://localhost:6080/vnc.html
```

![Connexion noVNC via SSH](captures/noVNC/22-connexion-novnc-via-tunnel-ssh.png)

## 4. Test du contrôle à distance

Nous avons exécuté quelques commandes et créé un fichier depuis le bureau distant pour vérifier le bon fonctionnement de noVNC.

```bash
whoami
hostname
echo $DISPLAY
touch ~/test-novnc.txt
ls -l ~/test-novnc.txt
```

![Test du contrôle à distance](captures/noVNC/23-test-controle-a-distance-novnc.png)

# Partie 6 : Démarrage automatique des services

## 1. Configuration du service VNC

Nous avons modifié le fichier suivant :

```bash
sudo nano /etc/tigervnc/vncserver.users
```

Nous avons ajouté :

```
:2=mld
```

Nous avons également configuré le fichier :

```bash
nano ~/.config/tigervnc/config
```

Contenu :

```ini
session=xfce
localhost
securitytypes=VncAuth
```

![Configuration du service VNC](captures/noVNC/24-configuration-service-vnc.png)

## 2. Activation du service VNC

Après avoir arrêté le serveur lancé manuellement, nous avons activé son démarrage automatique.

```bash
vncserver -kill :2
sudo systemctl enable tigervncserver@:2.service
sudo systemctl start tigervncserver@:2.service
sudo systemctl status tigervncserver@:2.service
```

![Activation du service VNC](captures/noVNC/25-activation-service-vnc.png)

## 3. Configuration du service noVNC

Nous avons créé un fichier de service pour permettre le démarrage automatique de noVNC.

```bash
sudo nano /etc/systemd/system/novnc.service
```

Contenu du fichier :

```ini
[Unit]
Description=noVNC WebSocket Proxy
After=network.target tigervncserver@:2.service
Requires=tigervncserver@:2.service

[Service]
Type=simple
User=mld
WorkingDirectory=/opt/noVNC
ExecStart=/usr/bin/websockify --web=/opt/noVNC 127.0.0.1:6080 127.0.0.1:5902
Restart=on-failure
RestartSec=5

[Install]
WantedBy=multi-user.target
```

![Configuration du service noVNC](captures/noVNC/26-configuration-service-novnc.png)

## 4. Activation du service noVNC

```bash
sudo systemctl daemon-reload
sudo systemctl enable novnc.service
sudo systemctl start novnc.service
sudo systemctl status novnc.service
```

![Activation du service noVNC](captures/noVNC/27-activation-service-novnc.png)

## 5. Vérification après redémarrage

Nous avons redémarré la machine Ubuntu.

```bash
sudo reboot
```

Après le redémarrage, nous avons vérifié l'état des services.

```bash
systemctl is-enabled tigervncserver@:2.service novnc.service
systemctl is-active tigervncserver@:2.service novnc.service
sudo ss -lntp | grep -E '5902|6080'
```

Nous avons constaté que les deux services avaient démarré automatiquement.

![Vérification après redémarrage](captures/noVNC/28-verification-services-apres-redemarrage.png)

## 6. Dernier test de connexion

Lors du dernier test, nous avons rencontré une erreur 404. Nous avons alors utilisé le port 6081 sur Windows tout en conservant le port 6080 sur Ubuntu.

```powershell
ssh -N -o ExitOnForwardFailure=yes -L 127.0.0.1:6081:127.0.0.1:6080 mld@192.168.56.101
```

Nous avons ensuite utilisé l'adresse :

```
http://127.0.0.1:6081/vnc.html
```

La connexion au bureau distant a réussi après le redémarrage.

![Connexion finale noVNC](captures/noVNC/29-connexion-novnc-apres-redemarrage.png)

# Difficultés rencontrées

Durant ce TP, nous avons rencontré quelques difficultés, notamment lors du lancement de XFCE et de la connexion finale à noVNC.

Nous avons également rencontré un problème avec le bureau graphique local d'Ubuntu. Après avoir terminé les tests, nous avons temporairement arrêté les services VNC et noVNC pour récupérer le bureau local. Leur configuration de démarrage automatique a été conservée.

Le problème de copier-coller entre Windows et Ubuntu reste à résoudre, mais il n'a pas empêché la réalisation du TP.

# Questions de réflexion

## 1. Quelle est l'utilité de Websockify dans l'architecture de noVNC ?

Websockify joue le rôle d'intermédiaire entre le navigateur web et le serveur VNC. Le navigateur utilise les WebSockets alors que le serveur VNC utilise une connexion TCP. Websockify permet donc à ces deux éléments de communiquer.

## 2. Quelles sont les différences entre noVNC et les autres clients VNC standards ?

La principale différence est que noVNC permet d'accéder à un bureau distant directement depuis un navigateur web sans installer de logiciel client.

Les clients VNC standards, comme TigerVNC Viewer, nécessitent une application spécifique. Ils utilisent directement le protocole VNC sur TCP, contrairement à noVNC qui utilise les WebSockets.

## 3. Quels sont les avantages et inconvénients de l'utilisation de noVNC par rapport à une application VNC native ?

### Avantages

- Pas besoin d'installer un logiciel client.
- Accessible directement depuis un navigateur web.
- Compatible avec différents systèmes d'exploitation.
- Possibilité de sécuriser la connexion avec SSH.

### Inconvénients

- Peut être moins performant qu'un client VNC natif.
- Nécessite une configuration supplémentaire avec Websockify.
- Certaines fonctionnalités comme le copier-coller peuvent être limitées.
- Dépend de la compatibilité du navigateur.

# Conclusion

Ce TP nous a permis de comprendre le fonctionnement de VNC et de noVNC à travers leur installation et leur configuration.

Nous avons réussi à accéder à notre machine Ubuntu à distance depuis Windows, d'abord avec TigerVNC Viewer puis directement depuis un navigateur web.

Nous avons également utilisé SSH pour sécuriser les connexions et configuré le démarrage automatique des deux services.
