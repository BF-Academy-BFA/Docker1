# Docker — Semaine 1, leçon 2 : lire et utiliser la CLI

*(Using the Docker command-line interface)*

## 1. Objectifs (Learning objectives)

- utiliser les deux formes de commandes Docker et lire l'aide intégrée (`--help`) ;
- nommer un conteneur et comprendre l'option `--rm` ;
- comprendre la couche inscriptible (*writable layer*) d'un conteneur ;
- lire la sortie de `docker info`.

## 2. Explication

### Deux écritures équivalentes

`docker ps` s'écrit aussi `docker container ls`, et `docker images` aussi `docker image ls`. La forme longue range les commandes **par objet** (`container`, `image`…) : c'est celle de la documentation officielle.

### L'aide intégrée

`docker --help` liste les commandes. `docker run --help` détaille toutes les options de `run`. C'est ta première source, avant internet.

### Le nom d'un conteneur

Sans option, Docker invente un nom (par exemple `vigorous_hypatia`). Avec `--name`, tu choisis. Un nom doit être **unique** et compter **au moins 2 caractères** (`--name a` est refusé par le daemon : `invalid container name (a): name must be at least 2 characters`).

### La couche inscriptible

Un conteneur = les couches de l'image (**lecture seule**) + **une couche inscriptible qui lui est propre**. Ce qui est écrit dedans disparaît avec le conteneur quand il est **supprimé**. Un autre conteneur créé à partir de la même image repart de l'image intacte. Les *volumes*, qui permettent de conserver des données, arrivent en semaine 5.

### L'option `--rm`

Supprime automatiquement le conteneur **à sa sortie**, avec sa couche inscriptible. **Commande à effet destructif sur ce conteneur** : à utiliser seulement pour un conteneur jetable.

## 3. Syntaxe

| Commande | Rôle |
|---|---|
| `docker container ls -a` | tous les conteneurs |
| `docker image ls` | les images locales |
| `docker run --name NOM IMAGE [CMD]` | lance un conteneur nommé |
| `docker run --rm IMAGE [CMD]` | lance un conteneur supprimé à sa sortie |
| `docker COMMANDE --help` | aide d'une commande |
| `docker info` | état du daemon |

## 4. Démonstration

```bash
docker run --name test1 ubuntu echo "bonjour"
docker container ls -a
docker run --rm ubuntu echo "bonjour"
docker container ls -a
```

- Dans le premier cas, le processus principal est `echo` : il se termine tout de suite.
- Dans le second, le conteneur est supprimé dès qu'il s'arrête.
- Aucune de ces commandes ne détruit autre chose que le conteneur jetable du second `run`.
- Si tu relances le premier `run` sans supprimer `test1`, Docker refuse : le nom est déjà pris.

## 5. Cas réel : SchoolNet

Quand on lance des commandes ponctuelles (un test, une commande de gestion Django) sans `--rm`, les conteneurs arrêtés s'accumulent dans `docker ps -a`. On donne des **noms explicites** aux services durables (par exemple `schoolnet-db`) et `--rm` aux commandes jetables.

## 6. Exercices (énoncés)

1. Exécute la démonstration et colle les sorties. Explique la différence dans `docker container ls -a` après chaque `run`. Pourquoi `test1` est-il en `Exited`, et que signifie le nombre entre parenthèses ? Cherche-le dans la documentation officielle.
2. Avec `docker run --help`, trouve l'option qui définit une variable d'environnement et celle qui publie un port. Donne leurs noms et reformule en une phrase ce que dit l'aide pour chacune.
3. Lis `docker info` : combien de conteneurs (en cours, arrêtés) et d'images vois-tu ? Compare avec `docker container ls -a` et `docker image ls`, et explique tout écart éventuel.
4. **Prédis** d'abord le résultat, puis exécute `docker run --name cont-a ubuntu touch /tmp/x` suivi de `docker run --name cont-b ubuntu ls /tmp`. Explique ce que tu observes avec les mots *couche inscriptible*.

## 7. Évaluation

Correction de tes réponses et note sur 100. Le test officiel de la semaine 1, sur les leçons 1 et 2, est prévu le samedi 5 décembre (seuil de validation : 80/100).

## 8. Glossaire (EN / FR)

| English | Français |
|---|---|
| command-line interface (CLI) | interface en ligne de commande |
| flag / option | option |
| help | aide |
| to name a container | nommer un conteneur |
| to remove | supprimer |
| writable layer | couche inscriptible |
| detached mode | mode détaché (en arrière-plan) |
| exit code | code de sortie |
| environment variable | variable d'environnement |
| to publish a port | publier un port |
| throwaway container | conteneur jetable |
