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

??