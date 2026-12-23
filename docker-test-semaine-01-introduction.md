# Docker — Test de la semaine 1 : introduction

*(Week 1 test: Docker fundamentals)*

**Durée indicative :** 1 h 30 à 2 h
**Note :** 100 points, validation à **80/100 (16/20)**
**Part d'anglais :** environ 10 %

## Consignes

- Travaille dans **Ubuntu** (WSL), pas dans le terminal Windows.
- Pour chaque question : écris ton **explication d'abord**, puis colle la **sortie** du terminal qui la confirme.
- Aucune aide extérieure (ni documentation, ni cours, ni internet) pour les parties A, C et D. La partie B se fait au terminal ; l'aide `--help` est autorisée.
- Aucune commande de ce test n'est destructive. Ne supprime rien avant la correction.
- Si tu ne sais pas, écris « je ne sais pas » plutôt que de laisser vide : une réponse honnête est exploitée pour la suite.

---

## Partie A : Compréhension (30 points)

### A1 (10 points)

Explique la différence entre une **image** et un **conteneur**, **sans** utiliser l'analogie classe/objet. Mentionne *read-only* et *writable layer*.

**Réponse :**

### A2 (10 points)

Un conteneur lance la commande `sleep 30`. Après 40 secondes, `docker ps` n'affiche rien, mais `docker ps -a` le montre.

Explique ce qui s'est passé, avec la notion de **processus principal (PID 1)**, et dis ce que montre la colonne `STATUS`.

**Réponse :**

### A3 (10 points)

1. Pour chaque action, dis qui agit parmi le **client**, le **daemon** et le **registre** :
   - (a) refuser un nom de conteneur invalide ;
   - (b) stocker des images à distance ;
   - (c) envoyer ta commande.
2. Explique pourquoi, sous Windows, `docker version` affichait un Client `windows/amd64` et un Server `linux/amd64`.

**Réponse :**

---

## Partie B : Implémentation (35 points)

### B1 (10 points)

Exécute :

```bash
docker run --name test-s1 alpine echo "hello"
```

Puis liste **tous** les conteneurs. Colle la sortie et explique le `STATUS` de `test-s1`.

**Explication :**

**Sortie :**

### B2 (10 points)

Crée un fichier dans un premier conteneur nommé `s1-a` (image `alpine`, commande `touch /tmp/note.txt`). Puis liste le contenu de `/tmp` dans un second conteneur nommé `s1-b`.

Colle les sorties et explique avec *writable layer*.

**Explication :**

**Sortie :**

### B3 (10 points)

Lance :

```bash
docker run -d --name s1-sleep alpine sleep 60
```

Montre-le **en cours d'exécution**, puis, **après plus de 60 secondes**, montre son nouvel état avec l'*exit code*. Explique la différence entre les deux affichages.

**Explication :**

**Sorties :**

### B4 (5 points)

Lance :

```bash
docker run --rm alpine echo "temporary"
```

Puis liste tous les conteneurs. Prouve qu'**aucun** conteneur n'a été conservé pour cette commande.

**Explication :**

**Sortie :**

---

## Partie C : Cas d'étude (20 points)

Un collègue te dit :

> « Hier j'ai lancé `docker run -it ubuntu bash`, j'ai créé un fichier de configuration, je suis sorti. Aujourd'hui je relance la même commande : le fichier a disparu, et j'ai maintenant une vingtaine de conteneurs arrêtés. »

### C1 (5 points)

Pourquoi le fichier est-il introuvable ?

**Réponse :**

### C2 (5 points)

Où se trouve-t-il, et comment retrouver le conteneur d'hier avec une commande vue cette semaine ?

**Réponse :**

### C3 (5 points)

Pourquoi une vingtaine de conteneurs arrêtés se sont-ils accumulés, et quelle bonne pratique les évite pour les commandes jetables ?

**Réponse :**

### C4 (5 points)

Quelle fonctionnalité de Docker, que tu verras plus tard, permettrait de conserver ce fichier ? Une hypothèse argumentée suffit.

**Réponse :**

---

## Partie D : Session d'anglais (15 points)

### D1 (6 points) : Translate into French

1. *A container stops when its main process exits.*
2. *Each container has its own writable layer on top of the read-only image layers.*
3. *The client sends the request to the daemon, which does the actual work.*

**Réponse :**

### D2 (5 points) : Explain in English

In one or two sentences: what is the difference between `docker ps` and `docker ps -a`?

**Answer:**

### D3 (4 points) : Use it

Write two English sentences about your own work, using `to pull` in one and `exit code` in the other.

**Answer:**

---

## Barème récapitulatif

| Partie | Thème | Points |
|---|---|---|
| A | Compréhension | 30 |
| B | Implémentation | 35 |
| C | Cas d'étude | 20 |
| D | Session d'anglais | 15 |
| | **Total** | **100** |

## Après le test

Une fois la correction faite, tu pourras supprimer **uniquement** tes conteneurs de test avec :

```bash
docker rm test-s1 s1-a s1-b s1-sleep
```

Cette commande supprime ces quatre conteneurs arrêtés et leur couche inscriptible, rien d'autre. Ne la lance pas avant ma correction.

## Glossaire (EN / FR)

| English | Français |
|---|---|
| main process | processus principal |
| to exit | se terminer |
| exit code | code de sortie |
| to pull | télécharger (une image) |
| actual work | travail réel |
| on top of | par-dessus |
