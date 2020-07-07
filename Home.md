# Welcome to the Catroweb API (CAPI) wiki!

Yes, the creators of this repository are aware that name selection is not their strong suit!

`catroweb.yaml` contains the Open API documentation for our api. If you need to change anything do it here. Currently we are working on securing a license for Swagger Hub so we can do a push feature to this very repository.

Snippet for generation:
```shell
java -jar ../openapi-generator-cli.jar generate \
    -i catroweb.yaml \
    -g php-symfony \
    -p sortParamsByRequiredFlag=true \
    -p skipFormModel=true \
    -p variableNamingConvention=snake_case \
    -p phpLegacySupport=false && vendor/bin/php-cs-fixer fix --allow-risky=yes --verbose --format=txt
```

Or with docker (on windows use powershell):
```shell
docker run --rm -v "${PWD}:/local" openapitools/openapi-generator-cli:v5.0.0-beta generate -i local/catroweb.yaml -g php-symfony -p sortParamsByRequiredFlag=true -p skipFormModel=true -p variableNamingConvention=snake_case -p phpLegacySupport=false -o /local
```


Additionally, you can run the code style fixer
```
docker run --rm -it -w=/app -v ${PWD}:/app oskarstark/php-cs-fixer-ga:latest --allow-risky=yes --verbose --format=txt
```
