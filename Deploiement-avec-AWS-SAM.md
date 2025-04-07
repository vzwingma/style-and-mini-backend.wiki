Cette page décrit les différentes étapes et configuration pour le déploiement du backend en mode serverless sur AWS API Gateway et AWS Lambda et AWS S3

# Création des templates de déploiement du backend 

Le backend est déployé sous forme d'AWS Lambda qui exécute la fonction NodeJS.

La procédure s'appuie sur la documentation [AWS](https://docs.aws.amazon.com/lambda/latest/dg/typescript-package.html)

## Initialisation de la topologie avec SAM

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

# Déploiement

## Déploiement applicatif

Le déploiement est réalisé via la commande : 

```bash
sam deploy --guided
```

Une fois fait, les ressources sont créées

```sh

CloudFormation events from stack operations (refresh every 5.0 seconds)
---------------------------------------------------------------------------------------------------------------------------------------------------------    
ResourceStatus                         ResourceType                           LogicalResourceId                      ResourceStatusReason
---------------------------------------------------------------------------------------------------------------------------------------------------------    
CREATE_IN_PROGRESS                     AWS::IAM::Role                         StyleMiniBackendQUARole                -
CREATE_IN_PROGRESS                     AWS::IAM::Role                         StyleMiniBackendQUARole                Resource creation Initiated
CREATE_COMPLETE                        AWS::IAM::Role                         StyleMiniBackendQUARole                -
CREATE_IN_PROGRESS                     AWS::Lambda::Function                  StyleMiniBackendQUA                    -
CREATE_IN_PROGRESS                     AWS::Lambda::Function                  StyleMiniBackendQUA                    Resource creation Initiated
CREATE_IN_PROGRESS                     AWS::Lambda::Function                  StyleMiniBackendQUA                    Eventual consistency check initiated    
CREATE_IN_PROGRESS                     AWS::Logs::LogGroup                    StyleMiniBackendLogGroup               -
CREATE_IN_PROGRESS                     AWS::ApiGateway::RestApi               ApiBackendQUA                          -
CREATE_IN_PROGRESS                     AWS::Logs::LogGroup                    StyleMiniBackendLogGroup               Resource creation Initiated
CREATE_COMPLETE                        AWS::Lambda::Function                  StyleMiniBackendQUA                    -
CREATE_COMPLETE                        AWS::Logs::LogGroup                    StyleMiniBackendLogGroup               -
CREATE_IN_PROGRESS                     AWS::ApiGateway::RestApi               ApiBackendQUA                          Resource creation Initiated
CREATE_COMPLETE                        AWS::ApiGateway::RestApi               ApiBackendQUA                          -
CREATE_IN_PROGRESS                     AWS::Lambda::Permission                StyleMiniBackendQUAApiBackendQUAANYa   -
                                                                              piv1uriPermissionProd
CREATE_IN_PROGRESS                     AWS::ApiGateway::Deployment            ApiBackendQUADeployment3d833685c4      -
CREATE_IN_PROGRESS                     AWS::Lambda::Permission                StyleMiniBackendQUAApiBackendQUAANYa   Resource creation Initiated
                                                                              piv1uriPermissionProd
CREATE_IN_PROGRESS                     AWS::ApiGateway::Deployment            ApiBackendQUADeployment3d833685c4      Resource creation Initiated
CREATE_COMPLETE                        AWS::Lambda::Permission                StyleMiniBackendQUAApiBackendQUAANYa   -
                                                                              piv1uriPermissionProd
CREATE_COMPLETE                        AWS::ApiGateway::Deployment            ApiBackendQUADeployment3d833685c4      -
CREATE_IN_PROGRESS                     AWS::ApiGateway::Stage                 ApiBackendQUAProdStage                 -
CREATE_IN_PROGRESS                     AWS::ApiGateway::Stage                 ApiBackendQUAProdStage                 Resource creation Initiated
CREATE_COMPLETE                        AWS::ApiGateway::Stage                 ApiBackendQUAProdStage                 -
CREATE_COMPLETE                        AWS::CloudFormation::Stack             style-mini-app-QUA                     -
---------------------------------------------------------------------------------------------------------------------------------------------------------    


Successfully created/updated stack - style-mini-app-QUA in eu-west-3
```


## Déploiement avec SAM et Github Actions

### Pipeline GitHub Actions

Le déploiement du backend est réalisé directement dans [GitHub Actions](https://github.com/vzwingma/style-and-mini-backend/actions) du projet

La description des étapes est décrite dans le fichier [Build on Main](https://github.com/vzwingma/style-and-mini-backend/blob/master/.github/workflows/build-on-main.yml) pour les versions Snapshot et dans le fichier [build on Tag](https://github.com/vzwingma/style-and-mini-backend/blob/master/.github/workflows/build-on-tags.yml) pour les versions Release

Ces pipelines sont représentées dans la figure suivante : 

![image](https://github.com/vzwingma/gestion-budget-serverless/assets/10505762/0983c43b-d25e-4a32-a669-0875d7728ee9)

- Build and Deploy: construit le package NodeJS, prépare les [fichiers de configuration SAM](https://github.com/vzwingma/style-and-mini-backend/tree/master/aws-deploy) et exécute le déployement sur AWS via SAM


### Configurations

Pour que le déploiement via SAM fonctionne, des paramètres sont définis dans la configuration `settings/secrets/actions` de GitHub: 

| Identifiant | Valeur |
|----|----|
| AWS_ACCESS_KEY_ID | L'identifiant de l'accès AWS (défini dans [IAM](https://us-east-1.console.aws.amazon.com/iamv2/home?region=eu-west-3#/home) ) |
| AWS_SECRET_ACCESS_KEY | La clé de l'accès AWS (défini dans [IAM](https://us-east-1.console.aws.amazon.com/iamv2/home?region=eu-west-3#/home) ) |
| DATABASE_NAME | Nom de la base de données |
| DATABASE_URL | URL de la base de données |
| API_AUTH | Login des API |
| API_PWD | Mot de passe des API |

_Remarque_ : pour que la transformation SED fonctionne correctement, la variable `DATABASE_URL` doit être structurée de la façon suivante : `mongodb\+srv:\/\/<login>:<mot_de_passe>@<url_du_cluster_atlas>.mongodb.net\/`

### CloudFormation - Déploiement avec SAM

Une fois exécutée, le déploiement créé et met à jour une pipeline CloudFormation : 

![Pipeline CloudFormation](https://github.com/vzwingma/gestion-budget-serverless/assets/10505762/059f8006-46f3-4114-81bf-be7d9fa9e2ba)

Cette pipeline construit 

- une API Gateway 
- une fonction Lambda pour chaque microservice.

![Composants déployés](https://github.com/vzwingma/gestion-budget-serverless/assets/10505762/1b3ab8be-5516-48f3-b72f-fad9d87802bf)

Pour chaque fonction Lambda, l'API Gateway est positionnée en frontal pour configurer et sécuriser les sollicitations aux Lambda

![image](https://github.com/vzwingma/gestion-budget-serverless/assets/10505762/53935c5f-0539-4e38-8a4a-dcd2fdddb025)

