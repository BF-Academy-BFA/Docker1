# Docker — Semaine 2, leçon 1 : les images

*(Docker images: layers, tags, and digests)*

## 1. Objectifs (Learning objectives)

À la fin de la leçon, tu dois savoir :

- expliquer ce qu'est une **image** et comment elle est faite de **couches** (*layers*) ;
- lire et construire le nom complet d'une image (registre, namespace, repository, tag) ;
- expliquer la différence entre un **tag** et un **digest**, et pourquoi `latest` est trompeur ;
- télécharger, lister, inspecter et examiner une image ;
- comprendre pourquoi Docker refuse parfois de supprimer une image.

## 2. Explication

### Une image est faite de couches

Une image est un modèle **en lecture seule** composé de **couches empilées**. Chaque couche enregistre un ensemble de modifications du système de fichiers (ajouter des fichiers, installer un paquet…). Chaque couche est identifiée par un **digest** (une empreinte `sha256:…`) calculé à partir de son contenu.

Conséquence importante : **les couches sont partagées**. Deux images construites sur la même base réutilisent les mêmes couches, stockées une seule fois sur le disque. Au téléchargement, Docker n'a pas besoin de récupérer une couche qu'il possède déjà (tu verras `Already exists` dans la sortie de `docker pull`).

### Le nom complet d'une image

```
[registre/][namespace/]repository[:tag]
docker.io / library / ubuntu : 22.04
```

Si tu n'écris pas le registre, c'est `docker.io` (Docker Hub). Si tu n'écris pas le namespace pour une image officielle, c'est `library`. Si tu n'écris pas le tag, c'est `latest`.

### Tag et digest

- Un **tag** est une étiquette lisible (`22.04`, `latest`). C'est un **pointeur modifiable** : son propriétaire peut le déplacer vers une nouvelle version de l'image.
- Un **digest** (`image@sha256:…`) désigne une version **précise et immuable** de l'image.
- `latest` n'est **pas** « la version la plus récente » : c'est simplement le tag utilisé quand aucun n'est précisé. En production, on **fixe une version** (*to pin a version*), par exemple `postgres:16`, pour que le déploiement d'aujourd'hui ressemble à celui de demain.

### Images officielles et images de la communauté

Sur Docker Hub, les **Docker Official Images** (namespace `library`) sont maintenues et documentées. Les autres appartiennent à des organisations ou à des particuliers (`organisation/nom`) : à vérifier avant utilisation (qui l'a publiée, à quand remonte la dernière mise à jour).

### Images de base (*base images*)

`ubuntu` est une image de base complète. `alpine` est une base minuscule (quelques Mo). Choisir sa base influence la **taille**, la **vitesse de téléchargement** et la **surface d'attaque**. On y reviendra en semaine 4.

## 3. Syntaxe

| Commande | Rôle |
|---|---|
| `docker pull IMAGE[:TAG]` | télécharge une image depuis le registre |
| `docker image ls` (ou `docker images`) | liste les images locales |
| `docker search TERME` | cherche des images sur Docker Hub |
| `docker image inspect IMAGE` | affiche les détails en JSON (architecture, couches, configuration) |
| `docker image history IMAGE` | affiche les couches et la commande qui a créé chacune |
| `docker image rm IMAGE` (ou `docker rmi`) | **supprime** une image locale |

> **⚠️ Commande destructive.** `docker image rm` supprime l'image de ta machine. Elle est retéléchargeable depuis le registre, mais pas une image que tu aurais construite toi-même. Docker **refuse** de supprimer une image utilisée par un conteneur, **même arrêté**. L'option `-f` (force) contourne ce garde-fou : **ne l'utilise pas** sans comprendre ses conséquences.

## 4. Démonstration

```bash
docker pull alpine
docker image ls
docker image history alpine
docker image inspect alpine
docker run --rm alpine cat /etc/os-release
```

- `docker pull alpine` : sans tag, c'est `alpine:latest`. Observe la ligne `Digest` en fin de sortie.
- `docker image ls` : compare la colonne `SIZE` d'`alpine` avec celle d'`ubuntu`.
- `docker image history` : chaque ligne est une instruction ayant construit l'image.
- `docker image inspect` : cherche `Architecture`, `Os` et `RootFS`.
- `--rm` supprime ce conteneur jetable après usage (leçon 2).

## 5. Cas réel : SchoolNet

Les services de SchoolNet reposent sur des images de base :

- le back Django part d'une image Python ;
- PostgreSQL et Redis ont leurs images officielles ;
- on **fixe la version majeure** de PostgreSQL pour éviter qu'une mise à jour inattendue casse la base.

Comme les couches sont partagées, plusieurs services construits sur la même base ne la stockent qu'une fois.

## 6. Exercices (énoncés)

1. Exécute `docker pull alpine` et lis la sortie. Combien de couches sont téléchargées ? Que représente la ligne `Digest` ? Que signifie `Status` ?
2. Avec `docker image ls`, compare les tailles d'`alpine` et d'`ubuntu`. Explique l'écart en lien avec le contenu d'une image de base.
3. Avec `docker image inspect alpine`, relève l'architecture, le système (`Os`) et le nombre de couches dans `RootFS`. Reformule chaque information avec tes mots.
4. Avec `docker image history alpine`, décris ce que tu vois. Quelles lignes ont une taille supérieure à 0 et lesquelles n'ajoutent pas de contenu ?
5. Tente `docker image rm hello-world` (sans `-f`). Lis le message entier : que te dit Docker, et pourquoi refuse-t-il ? Ne force surtout pas la suppression.
6. Lis la page « What is an image? » de la documentation officielle. Donne en 3 phrases la différence entre un **tag** et un **digest**, et explique pourquoi utiliser `latest` en production est risqué.

## 7. Évaluation

Correction de tes réponses et note sur 100. Seuil de validation de la semaine : 80/100.

## 8. Glossaire (EN / FR)

| English | Français |
|---|---|
| layer | couche |
| digest | empreinte (identifiant immuable) |
| tag | étiquette de version |
| to pull | télécharger |
| to push | publier (envoyer vers un registre) |
| base image | image de base |
| official image | image officielle |
| to pin a version | fixer une version |
| image ID | identifiant d'image |
| to inspect | inspecter |
| to remove (rm) | supprimer |
| to force | forcer |
| attack surface | surface d'attaque |
