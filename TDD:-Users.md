# User

Users must be stored in the database to allow data to be migrated between running versions of the application.

## Storage

User objects will probably be very small: just enough information to be able to associate a human being using the service with their Riot account (by way of [RSO](https://developer.riotgames.com/docs/lol#rso-integration) which will be its own bit of trouble) and associate a user to multiple challenges they may be a member of. This should be doable with as little as two datapoints: a UUID for a primary key and the Riot ID.

```
{
    "id": UUID,
    "riot_id": string
}
```

Note that since the `riot_id` itself is guaranteed unique, it might serve as a primary key itself. However, Riot IDs *are* able to change over time. Also note that, while resident in memory, the application will additionally need to hold an access key that should not be stored back to the database.

## Handle changing Riot IDs

TODO

## Riot Sign-On

Authentication will use Riot Sign-On. Users who are able to present an authenticated token for a given Riot ID will be granted ownership to the associated User object. This implies that if Bob can log into Riot as Alice, Bob *is* Alice for the purposes of Nuzlolcke.