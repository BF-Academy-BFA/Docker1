# Docker — Semaine 1, leçon 1 : pourquoi Docker, et comment il fonctionne

*(Why Docker? How does it work?)*

## 1. Objectifs (Learning objectives)

À la fin de la leçon, tu dois savoir :

- expliquer le problème que Docker résout ;
- distinguer machine virtuelle (VM) et conteneur (*container*) ;
- distinguer **image** et **conteneur** ;
- nommer les trois composants (client, daemon, registre) et dire ce que fait chacun ;
- lancer un conteneur et lire l'état de tes conteneurs et de tes images.

## 2. Explication

### Le problème

Une application dépend d'un système, d'une version de Python, de bibliothèques et de services (PostgreSQL, Redis). Si ces éléments diffèrent entre deux machines, l'application casse sur l'une et marche sur l'autre : c'est le fameux *"it works on my machine"*. Docker empaquette l'application **et son environnement** pour qu'ils soient identiques partout.

### Machine virtuelle

Un hyperviseur (*hypervisor*) simule du matériel, et chaque VM y installe un système complet avec son propre noyau (*kernel*). C'est lourd : Go de disque, démarrage en minutes.

### Conteneur

Un conteneur est un **processus isolé** sur le noyau de l'hôte (*host*). Linux fournit l'isolation avec deux mécanismes :

- les **namespaces** : ce que le processus voit (ses propres processus, son réseau, ses fichiers) ;
- les **cgroups** : ce qu'il peut consommer (CPU, mémoire).

Pas de noyau supplémentaire : démarrage en secondes, quelques Mo.

| | Machine virtuelle | Conteneur |
|---|---|---|
| Noyau | son propre noyau | **noyau de l'hôte partagé** |
| Taille | Go | Mo |
| Démarrage | minutes | secondes |
| Isolation | matérielle (hyperviseur) | processus (namespaces, cgroups) |

### Image et conteneur

- Une **image** est un modèle **en lecture seule** (*read-only*), fait de couches (*layers*) : système minimal, dépendances, code, configuration. Ce n'est **pas** un processus.
- Un **conteneur** est une instance **en cours d'exécution** d'une image : un processus isolé, avec son propre système de fichiers. Ce n'est **pas** un thread.
- Une image peut engendrer plusieurs conteneurs.

### Architecture

| Composant | Rôle |
|---|---|
| **Client** (`docker`) | la commande que tu tapes ; envoie les requêtes |
| **Daemon** (`dockerd`) | le programme qui **fait le travail** : construit les images, crée et lance les conteneurs, gère réseaux et volumes |
| **Registre** (*registry*, Docker Hub par défaut) | dépôt distant d'images, comparable à npm pour les paquets JavaScript |

Le client et le daemon sont **deux programmes distincts** qui dialoguent par une API. Sous Windows, Docker Desktop fait tourner le daemon **Linux** dans une VM légère (WSL 2) : c'est pourquoi, depuis PowerShell, `docker version` affiche un Client `windows/amd64` et un Server `linux/amd64`. Les images appartiennent au **daemon** : elles sont partagées entre le terminal Windows et Ubuntu.

## 3. Syntaxe

Forme générale : `docker COMMANDE [OPTIONS] [ARGUMENTS]`

| Commande | Rôle |
|---|---|
| `docker run IMAGE` | télécharge l'image si absente (*pull*), crée un conteneur, le démarre |
| `docker ps` | liste les conteneurs **en cours d'exécution** |
| `docker ps -a` | liste **tous** les conteneurs, même arrêtés (`-a` = *all*) |
| `docker images` | liste les images stockées localement |
| `docker info` | informations sur le daemon |

## 4. Démonstration

```bash
docker run -it ubuntu bash
```

- `-i` (*interactive*) garde l'entrée standard ouverte ;
- `-t` alloue un **pseudo-terminal** (pseudo-TTY) ;
- `ubuntu` est l'image, `bash` la commande lancée dedans.

Une fois dedans :

```bash
cat /etc/os-release
ps aux
exit
```

Le conteneur s'arrête quand `bash` se termine, mais il **n'est pas supprimé** : il reste visible avec `docker ps -a`.

## 5. Cas réel : SchoolNet

Le back utilise Django, PostgreSQL, Redis et Celery. Avec Docker, chacun de ces services tourne dans **son propre conteneur**, issu de sa propre image, et Docker Compose les lance ensemble. Un nouveau développeur démarre la même pile avec une seule commande, sans rien installer d'autre que Docker. Django et Celery utilisent souvent **la même image** (même code) avec des commandes de démarrage différentes.

## 6. Exercices (énoncés)

1. Lance `docker run hello-world` deux fois, puis `docker images`. Qu'est-ce qui a changé entre la première et la deuxième exécution, et pourquoi ?
2. Lance `docker run -it ubuntu bash`. Que contient `/etc/os-release` ? Combien de processus voit `ps aux` ?
3. Après le `exit`, compare `docker ps` et `docker ps -a`. Que t'apprend ce que tu vois sur le cycle de vie d'un conteneur ?
4. Explique en 3 phrases, avec tes mots, la différence entre une image et un conteneur.
5. Pour SchoolNet, combien de conteneurs minimum, lesquels, et pourquoi pas un seul ?
6. Trouve dans la documentation officielle la page de `docker run` et l'explication de `-it`.

## 7. À retenir (Key takeaways)

1. Un conteneur vit **tant que son processus principal (PID 1)** tourne. Quand il se termine, le conteneur passe à l'état **Exited** : il n'est pas supprimé, il n'apparaît plus que dans `docker ps -a`.
2. `-it` ne maintient **pas** un conteneur en vie : il donne seulement un terminal interactif.
3. `docker ps` liste des **conteneurs**, `docker images` des **images**.
4. Dans un conteneur, `ps aux` ne montre que **ses propres processus** (isolation par namespace) : ici `bash` (PID 1) et `ps`.
5. Une image embarque **son propre système de fichiers et ses bibliothèques**, indépendants de l'hôte ; seul le **noyau** est partagé.
6. Les images sont **en lecture seule** ; chaque conteneur ajoute **sa propre couche inscriptible** (*writable layer*). Ce qui est écrit dans un conteneur n'apparaît pas dans un autre.
7. Un nom d'image complet : `[registre/][namespace/]repository[:tag]`. Avec `docker run ubuntu`, les valeurs par défaut sont `docker.io`, `library` et `latest`.
8. La première exécution de `hello-world` affiche `Unable to find image … locally` puis `Pulling from …` : le daemon télécharge l'image depuis le registre. Aux exécutions suivantes, l'image est déjà **locale**, plus de téléchargement.

## 8. Glossaire (EN / FR)

| English | Français |
|---|---|
| container | conteneur |
| image | image |
| layer | couche |
| read-only | en lecture seule |
| writable layer | couche inscriptible |
| registry | registre d'images |
| repository | dépôt (d'images) |
| tag | étiquette de version d'une image |
| namespace | espace de noms |
| daemon | démon (service d'arrière-plan) |
| host | hôte |
| kernel | noyau |
| hypervisor | hyperviseur |
| to pull an image | télécharger une image |
| main process (PID 1) | processus principal |
