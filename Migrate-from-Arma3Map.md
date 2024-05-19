# Migrate from Arma3Map

## Custom applications

GameMapStore includes backward compatibles scripts for applications designed with Arma3Map.

You have to change the base path of scripts references.

Replace : `https://jetelain.github.io/Arma3Map` or `https://mapsdata.plan-ops.fr` by `https://atlas.plan-ops.fr/data/1`

## Arma3TacMap instance

For an existing Arma3TacMap instance, you have to set this setting in the `appsettings.json` (or `appsettings.Production.json`):
```json
{
  ...
  "Arma3MapEndpoint": "https://atlas.plan-ops.fr/data/1"
}
```

