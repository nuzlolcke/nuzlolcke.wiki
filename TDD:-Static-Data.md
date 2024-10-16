# Static Data

## Data Dragon

[Data Dragon](https://developer.riotgames.com/docs/lol#data-dragon) is Riot's official source for data related to the game. Nuzlolcke should only need access to champion data (for displaying champion icons and tracking champion challenge progress via champion ID).

### Updating

As new patches are released, Nuzlolcke will have to update its cached version of Data Dragon. Since the cache strategy itself is still TBD, any cache invalidation from Data Dragon updates will also be TBD. I imagine we'll have a small redis cache or similar populated with the champion data, with a lambda running on a timer to see if the Data Dragon version has incremented and, if so, invalidating that redis cache.