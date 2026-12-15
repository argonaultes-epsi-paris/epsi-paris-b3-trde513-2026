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

Résultat

```
IMAGE          CREATED        CREATED BY                                      SIZE      COMMENT
dc42dc8d3559   22 hours ago   CMD ["echo" "the first code is in a layer, u…   0B        buildkit.dockerfile.v0
<missing>      22 hours ago   RUN /bin/sh -c echo "B320206" # buildkit        4.1kB     buildkit.dockerfile.v0
<missing>      22 hours ago   RUN /bin/sh -c apt update -y # buildkit         21.7MB    buildkit.dockerfile.v0
<missing>      3 weeks ago    # debian.sh --arch 'amd64' out/ 'trixie' '@1…   134MB     debuerreotype 0.17
```


Pour construire des images sur une plateforme différente de la plateforme hébergeant le processus de construction :

```bash
docker build --platform=arm64,amd64  -t gaelroustan/secret:1 -f secret1 .
```

## Exercice 4

Récupérer et analyser l'image pour extraire un code caché dans l'image.

L'image à récupérer est `gaelroustan/secret:2`.

```bash
docker run gaelroustan/secret:2
```

Résultat

```bash
cat: /wrong/path/to/secret.txt: No such file or directory
```

Interprétation

La commande `cat` est utilisée au démarrage du conteneur mais échoue car le fichier fourni n'existe pas.

```bash
docker image history gaelroustan/secret:2
```

Résultat

```
IMAGE          CREATED        CREATED BY                                      SIZE      COMMENT
4e286871b34e   21 hours ago   CMD ["/wrong/path/to/secret.txt"]               0B        buildkit.dockerfile.v0
<missing>      21 hours ago   ADD secret.txt . # buildkit                     12.3kB    buildkit.dockerfile.v0
<missing>      21 hours ago   ENTRYPOINT ["cat"]                              0B        buildkit.dockerfile.v0
<missing>      21 hours ago   WORKDIR /app/                                   8.19kB    buildkit.dockerfile.v0
<missing>      22 hours ago   RUN /bin/sh -c apt update -y # buildkit         21.7MB    buildkit.dockerfile.v0
<missing>      3 weeks ago    # debian.sh --arch 'amd64' out/ 'trixie' '@1…   134MB     debuerreotype 0.17
```

Solution 1 : modifier le point d'entrée pour vérifier la présence d'un fichier dans le dossier `/app`

```bash
docker run --entrypoint ls gaelroustan/secret:2 /app/
```

Modifier la commande pour afficher le contenu du fichier `/app/secret.txt`

```bash
docker run --entrypoint cat gaelroustan/secret:2 /app/secret.txt
```

Solution 2

Ne pas modifier le point d'entrée

```bash
docker run gaelroustan/secret:2 /app/secret.txt
```
## Exercice 5 : Création de l'image secret:1

Prérequis : installer l'extension containers dans [VSCode](https://marketplace.visualstudio.com/items?itemName=ms-azuretools.vscode-containers)/[Codium](https://open-vsx.org/vscode/item?itemName=ms-azuretools.vscode-containers).

Afficher les étapes de création de l'image

```bash
docker image history gaelroustan/secret:1
```

Pour utiliser le fichier Dockerfile et déclencher la création d'une image en suivant les instructions présentes dans le fichier en question.

```bash
docker build -t mysecret:20261215 -f ./secret1/Dockerfile.secret1 ./secret1
```

Pour vous documenter sur les instructions Dockerfile disponibles, voir la [documentation officielle](https://docs.docker.com/reference/dockerfile/).

### Etape à suivre pour partager une image

1. Créer un compte sur docker hub
2. Créer un repository sur docker hub
3. Se connecter avec avec ce compte depuis le CLI docker

```bash
docker login -u <account>
```

4. Créer un alias pour l'image à uploader

```bash
docker tag mysecret:20261215 gaelroustan/mysecret:20261215
```

5. Uploader l'image

```bash
docker push gaelroustan/mysecret:20261215
```

## Exercice compose

1. Créer un fichier compose.yaml pour déclarer les différents services à créer.

Déclencher la création des services référencés dans le fichier via la command `up`.

```bash
docker compose up
```

Ou bien spécifier explicitement le fichier de configuration

```bash
docker compose -f miniinfra/compose.yaml up
```

Lancer en tâche de fond les services, ajouter l'option `-d`

```bash
docker composer up -d
```

En cas d'erreur sur le démarrage d'un conteneur d'un service.

```bash
docker compose logs crm
```

Pour détruire complètement l'environnement plutôt que de faire des mises à jour

```bash
docker compose down
```

Attention à bien configurer l'accès à la dernière en consultant la [documentation](https://hub.docker.com/search?q=adminer).

Tester de se connecter à la base de données hr

```bash
docker compose exec hr mysql -u admin hr -p
```