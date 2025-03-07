# Déploiement du backend 

Le backend est déployé sous forme d'AWS Lambda qui exécute la fonction NodeJS.

La procédure s'appuie sur la documentation [AWS](https://docs.aws.amazon.com/lambda/latest/dg/typescript-package.html)

## Initialisation de la topologie

- Sur AWS, créer la topologie de déploiement avec l'Infrastructure Composer

![image](https://github.com/user-attachments/assets/eb93aa50-cfcb-405e-901c-18a12b1e5d17)

- Ensuite exporter ce fichier dans le repo sous le nom `template-infra-composer.yml`

## Build

A la racine, lancer l'exécution SAM Build

```sh
sam build -t aws-deploy\template-infra-composer.yml
```

ce qui donne le résultat suivant : 

```log
~\style-and-mini-backend> sam build -t template-infra-composer.yaml
Building codeuri: ~\style-and-mini-backend runtime: nodejs18.x metadata: {'BuildMethod': 'esbuild', 'BuildProperties': {'EntryPoints': ['src/index.ts'],     
'External': ['@aws-sdk/*', 'aws-sdk'], 'Minify': True}} architecture: x86_64 functions: StyleMiniBackend
Running NodejsNpmEsbuildBuilder:CopySource
Running NodejsNpmEsbuildBuilder:NpmInstall
Running NodejsNpmEsbuildBuilder:EsbuildBundle

Build Succeeded

Built Artifacts  : .aws-sam\build
Built Template   : .aws-sam\build\template.yaml

Commands you can use next
=========================
[*] Validate SAM template: sam validate
[*] Invoke Function: sam local invoke
[*] Test Function in the Cloud: sam sync --stack-name {{stack-name}} --watch
[*] Deploy: sam deploy --guided
```

## Déploiement

Le déploiement est réalisé via la commande : 

```bash
sam deploy --guided
```