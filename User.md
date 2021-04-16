Any connected client is considered a user. User is the base status and only allows access to a limited set of commands.

## Abilities
A user may:
* **Buzz** (provided there is no active buzz) with the `buzz` command.
* **Chat** with others using the `chat` command

## Attributes
A user has five attributes stored by the [server](server):
* **Name**, the text displayed on-screen to identify the user
* **Real name**, a unique identifier used to track points
* **Team**, which team the user is on
* **[Host](Host)**, whether the user is the host
* **Points**, how many points the user has