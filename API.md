# Base paths

 - Primary (Hosted in France) : https://atlas.plan-ops.fr/api/v1/
 - Mirror (Hosted in Germany) : https://de.atlas.plan-ops.fr/api/v1/

# Security

No authentication is required.

# Availability

Rate limiting may apply and System may have few seconds interruptions.

If you get Http 429 (Too Many Requests), or Http 503 (Service Unavailable):
- Wait few second
- Retry
- If still not available, fail over to mirror/primary

# Endpoints

[OpenApi 3 Description](https://raw.githubusercontent.com/jetelain/GameMapStorage/main/GameMapStorageWebSite/openapi.json)

## GET `games`

Lists supported games.

Example: https://atlas.plan-ops.fr/api/v1/games

## GET `games/{id or name}`

Gives game informations, standard colors and standard markers.

Examples: 
- https://atlas.plan-ops.fr/api/v1/games/arma3
- https://atlas.plan-ops.fr/api/v1/games/1

## GET `games/{id or name}/maps`

Lists game maps and available layers.

Examples: 
- https://atlas.plan-ops.fr/api/v1/games/arma3/maps
- https://atlas.plan-ops.fr/api/v1/games/1/maps

## GET `games/{id or name}/maps/{id or name}`

Gives map informations, layers and locations.

Examples:
- https://atlas.plan-ops.fr/api/v1/games/arma3/maps/abramia
- https://atlas.plan-ops.fr/api/v1/games/1/maps/1