**`online`** is a [command](command) sent by the [server](server) to [clients](client) containing information about the [users](user) currently connected. It takes parameters of the following form:
```
{
    "users": {
        "user": string,
        "points": number
    }[],
    "teams": {
        "team": string,
        "points": number,
        "users": {
            "user": string,
            "points": number
        }[]
    }[]
}
```
The `users` field contains users not in a team. Users in a team are contained in the `users` field of their respective team (in the `teams` field).