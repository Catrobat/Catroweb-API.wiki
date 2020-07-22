# Welcome to the Catroweb API (CAPI) wiki!

Yes, the creators of this repository are aware that name selection is not their strong suit!

`catroweb.yaml` contains the Open API documentation for our api. If you need to change anything do it there. Currently we are working on securing a license for Swagger Hub so we can do a push feature to this very repository.

## Snippets for code generation:

1) delete all old auto generated files to prevent unused files from existing

```
run --rm -v "${PWD}:/local" openapitools/openapi-generator-cli:v5.0.0-beta generate -i local/catroweb.yaml -g php-symfony -p sortParamsByRequiredFlag=true -p skipFormModel=true -p variableNamingConvention=snake_case -p phpLegacySupport=false -o /local
```

2) Generate the code (based on catroweb.yml, might need to download the jar file first!)
```shell
java -jar ../openapi-generator-cli.jar generate \
    -i catroweb.yaml \
    -g php-symfony \
    -p sortParamsByRequiredFlag=true \
    -p skipFormModel=true \
    -p variableNamingConvention=snake_case \
    -p phpLegacySupport=false && vendor/bin/php-cs-fixer fix --allow-risky=yes --verbose --format=txt
```

2) Or with docker (On windows use powershell):
```shell
docker run --rm -v "${PWD}:/local" openapitools/openapi-generator-cli:v5.0.0-beta generate -i local/catroweb.yaml -g php-symfony -p sortParamsByRequiredFlag=true -p skipFormModel=true -p variableNamingConvention=snake_case -p phpLegacySupport=false -o /local
```

3) Additionally, you should run the code style fixer
```
docker run --rm -it -w=/app -v ${PWD}:/app oskarstark/php-cs-fixer-ga:latest --allow-risky=yes --verbose --format=txt
```

4) create new branch, commit, push and create Pull Request

## Or let the machines work for you:

We have a workflow to automatically do all this for you.

1) On Github go to **Actions** tab
2) Click on "**Code Generation Pull Request**" workflow
3) Click on "**Run workflow**"
4) Choose branch (develop)
5) Run workflow and enjoy the auto generated code/PR


