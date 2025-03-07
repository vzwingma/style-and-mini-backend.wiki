# Initialisation de la topologie

- Sur AWS, créer la topologie de déploiement avec l'Infrastructure Composer

![image](https://github.com/user-attachments/assets/eb93aa50-cfcb-405e-901c-18a12b1e5d17)

- Ensuite exporter ce fichier dans le repo sous le nom `template-infra-composer.yml`

## Build

A la racine, lancer l'exécution SAM Build

``sh
sam build -t aws-deploy\template-infra-composer.yml
``