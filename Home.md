Bienvenue !
Cette documentation contient tout ce qu’il vous faut savoir pour travailler et
contribuer à ce projet.

- [TODO](#todo)
- [Composants](#composants)
- [Ressources externes](#ressources-externes)

## TODO

Voici les prochaines choses à réaliser. Nous essayons le passage par les issues Github pour ce qui est lié au travail détaillé sur le projet.
Une spécification complémentaire est disponible sur https://docs.google.com/spreadsheets/d/1og5tSN0T0ya20d342HWWzJqciM83ro5o3ATLGI0n1LE/edit#gid=1870166901

Pour cela les issues sont groupées en milestones.

* [ ] _(En cours)_ [0.1 — MVP](https://github.com/lachouettecoop/souscriptions/milestone/1)
  * En tant que Chouettos ayant adhéré à l’association, je peux me connecter à l’application avec mes identifiants actuels. Il m’est alors proposé de préremplir mes informations de souscription, et je peux modifier celles-ci tant que le BdM ne les a pas validé.
  * En tant que membre autorisé du BdM, je peux voir les informations saisies afin de les valider et homogénéïser. Une fois les informations valides, je peux bloquer leur édition par le Chouettos.
* [ ] [0.2 — Promotion et suivi](https://github.com/lachouettecoop/souscriptions/milestone/2)
  * Prochaines dates de réunions de souscription.
  * Suivi des dossiers d’inscription
  * Saisie des informations manquantes durant la réunion (compte Photographe)
  * Retours des essais de la 0.1

## Composants

Les principaux composants disponibles pour créer vos écrans.

- [`<Auth>`](https://github.com/lachouettecoop/souscriptions/wiki/-Auth-)

## Ressources externes

Quelques liens et projets pour inspiration / documentation additionnelle.

### Styles

- https://rebassjs.org/getting-started
- http://clrs.cc/
- https://github.com/lachouettecoop/souscriptions/blob/master/src/LCCTheme.js#L4

### Authentification Node

- https://github.com/auth0/express-jwt
- https://github.com/MichielDeMey/express-jwt-permissions
- https://github.com/fastify/fastify-auth/blob/master/example.js

### Base de données

- https://gist.github.com/drodsou/1a72d843bc7842903601bb9f0e77173e

### Upload de fichiers

- https://www.npmjs.com/package/multer

### Formulaires

- https://www.npmjs.com/package/react-albus
- https://github.com/jaredpalmer/formik/blob/master/examples/MultistepWizard.js

