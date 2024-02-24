toggler

FeatureConfig1.yaml (aka return format)

schema:
    properties:
        - is_cool
            type: bool
    required:
        - is_cool



{
    
}


server → ui 
    feature config scheme:
        * kwargs format
        * return values format
        * default values for required return values

    conditions depending on kwargs:
        each condition:
            * returns values according to schema's return format
            * condition result overrides feature config's default values




services

scheme

Get<Name>Config(kwargs) → server.values


client:
    generate models for kwargs and return values on client side
    library to call server methods, eg:
        client->Evaluate(json) -> json
        client->EvaluateFeatureConfig(FeatureConfigKwargs) -> FeatureConfigValues

openapi.yaml
    /evaluate

apiClient


featureClient := FeatureConfigClient(apiClient)

args := Kwargs {
...
}

featureClient->Evaluate(args) -> FeatureConfigValues

