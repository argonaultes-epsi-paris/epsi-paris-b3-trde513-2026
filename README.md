# TP

## Exercice 1

### Introduction

```bash
docker run --name tpdocker -e POSTGRES_DB=tpdocker -e POSTGRES_PASSWORD=password postgres:latest
```

La commande docker run

1. Télécharger l'image si elle n'est pas déjà présente en local
2. Créer le conteneur d'après les options fournies
3. Démarrer le conteneur


Ajouter l'option `--rm` pour supprimer immédiatement le conteneur lorsque celui-ci est arrếté.

Ajouter l'option `-d` pour démarrer en tâche de fond le conteneur.

Pour redémarrer un conteneur arrêté, utiliser la commande

```bash
docker start <id_container/name>
```

Pour lister les conteneurs actifs et inactifs

```bash
docker ps -a
```

### Connexion depuis le conteneur existant

Utiliser la commande `docker exec` pour démarrer un nouveau processus `psql` dans le conteneur actif.

```bash
docker exec -it tpdocker psql -h localhost -U postgres
```

### Connexion depuis un second conteneur basé sur la même image

#### Solution 1

```bash
docker run --rm --name clientpostgres -e POSTGRES_PASSWORD=password postgres:latest
```

Récupérer l'adresse IP

```bash
docker inspect tpdocker
```

Ou bien plus spécifiquement l'adresse IP privée affectée au conteneur au sein du réseau bridge

```bash
docker inspect tpdocker --format='{{.NetworkSettings.Networks.bridge.IPAddress}}'
```

Déclencher la connexion du client psql vers le serveur postgres hébergé par le conteneur tpdocker

```bash
docker exec -it clientpostgres psql -h 172.17.0.3 -U postgres
```

#### Solution 2

Créer un conteneur en modifiant le processus démarré au départ

```bash
docker run --rm -it --name clientpostgres postgres:latest psql -h 172.17.0.3 -U postgres
```

## Exercice 2

Consulter la [documentation officielle de Portainer](https://docs.portainer.io/start/install-ce/server/docker).


Commande à utiliser pour créer le conteneur portainer

```bash
docker run -d -p 10000:9443 --name portainer --restart=always portainer/portainer-ce:lts
```

Arrêter et détruire le conteneur nouvellement créé

```bash
docker stop portainer
docker rm portainer
```

Recréer avec les options manquantes

```bash
docker run -d -p 10000:9443 --name portainer -v /var/run/docker.sock:/var/run/docker.sock  --restart=always portainer/portainer-ce:lts
```

Pouvoir sauvegarder les modifications entre 2 suppressions de conteneur

```bash
docker volume create portainer_data
docker run -d -p 10000:9443 --name portainer -v /var/run/docker.sock:/var/run/docker.sock -v portainer_data:/data --restart=always portainer/portainer-ce:lts
```
## Exercice 3

Récupérer et analyser l'image pour extraire un code caché dans l'image.

L'image à récupérer est `gaelroustan/secret:1`.

Etape 1

Lancer en premier plan

```bash
docker run gaelroustan/secret:1
```

Utiliser la commande `docker image history`

```bash
docker image history gaelroustan/secret:1
```


Pour construire des images sur une plateforme différente de la plateforme hébergeant le processus de construction :

```bash
docker build --platform=arm64,amd64  -t gaelroustan/secret:1 -f secret1 .
```

## Exercice 4

Récupérer et analyser l'image pour extraire un code caché dans l'image.

L'image à récupérer est `gaelroustan/secret:2`.