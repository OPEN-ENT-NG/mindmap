# À propos de l'application Carte Mentale

- Licence : [AGPL v3](http://www.gnu.org/licenses/agpl.txt) - Copyright Edifice, Région Hauts-de-France
- Développeur(s) : Edifice 
- Financeur(s) : Edifice, Région Hauts-de-France
- Description : Application de conception de carte mentale. L'application permet de construire en ligne une carte mentale, de la partager et de l'exporter. Elle s'appuie sur une librairie issue de http://www.wisemapping.com/.

# Documentation technique

## Build

Le front (`frontend/`, voir `frontend/README.md`) est copié dans les ressources du backend avant le build Maven. Séquence suivie par la CI (`Jenkinsfile`), avec Docker :

<pre>
    cd frontend && ./build.sh clean init build && cd ..
    # copie de frontend/dist et frontend/old dans backend/src/main/resources (voir Jenkinsfile)
    cd backend && ./build.sh init clean install
</pre>

Sans Docker (Node/pnpm et Maven installés localement), `./build.sh` sans argument à la racine enchaîne les mêmes étapes.

## Déployer dans ent-core

## Configuration

Dans le fichier `backend/deployment/mindmap/conf.json.template` :

Déclarer l'application dans la liste :
<pre>
{
  "name": "net.atos~mindmap~${mindmapVersion}",
  "config": {
    "main" : "net.atos.entng.mindmap.Mindmap",
    "port" : 8666,
    "auto-redeploy": false,
    "app-name" : "Mindmap",
    "app-address" : "/mindmap",
    "app-icon" : "mindmap-large",
    "app-type" : "END_USER",
    "host": "${host}",
    "ssl" : $ssl,
    "userbook-host": "${host}",
    "integration-mode" : "HTTP",
    "app-registry.port" : 8012,
    "mode" : "${mode}",
    "entcore.port" : 8009
  }
}
</pre>

Il n'y a plus de route à déclarer : dans le springboard, Traefik envoie `/mindmap` au module, que vertx-service-launcher enregistre automatiquement (préfixe tiré de `path-prefix`, ou à défaut du nom de la classe `main` en minuscules).

# Présentation du module

## Fonctionnalités

La Carte Mentale permet d’organiser des idées, des concepts, des prises de notes sous forme d'un schéma permettant de représenter le fonctionnement de la pensée.

Des permissions sur les différentes actions possibles sur les cartes mentales, dont la contribution et la gestion, sont configurées dans les cartes mentales (via des partages Ent-core).
Le droit de lecture, correspondant à qui peut consulter la carte mentale est également configuré de cette manière.

La Carte Mentale met en œuvre un comportement de recherche sur le nom et la description des cartes.

## Modèle de persistance

Les données du module sont stockées dans une collection Mongo "mindmap".

## Modèle serveur

Le module serveur utilise un contrôleur de déclaration :

- `MindmapController` : Point d'entrée à l'application, Routage des vues, sécurité globale et déclaration de l'ensemble des comportements relatifs aux cartes mentales (liste, création, modification, destruction, export et partage)

Le contrôleur étend les classes du framework Ent-core exploitant les CrudServices de base.

Le module serveur met en œuvre deux évènements issus du framework Ent-core :

- `MindmapRepositoryEvents` : Logique de changement d'année scolaire
- `MindmapSearchingEvents` : Logique de recherche

Un jsonschema permet de vérifier les données reçues par le serveur, il se trouve dans le dossier "src/main/resources/jsonschema".

## Modèle front-end

Le front est une application React + Vite (`frontend/src`, voir `frontend/README.md`). L'ancien front AngularJS (`frontend/old`, avec `model.mindmaps.all`) est encore copié dans le backend au build.
