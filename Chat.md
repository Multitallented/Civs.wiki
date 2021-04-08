# Chat Channels

| Chat Channel  | Toggle Command | Description |
| ------------- | ------------- | ------------- | 
| global  | /cv gc  | Default chat channel, that all players have access to |
| local | /cv lc | Messages players that are within 100 blocks radius |
| friend | /cv fc | Sends messages to those that are on player's friendlist |
| town | /cv tc [Optional townname*] | Chat among town residents |
| nation | /cv nc ** | Chat among nation members |
| alliance | /cv ac | Chat among alliance members |

* Argument is mandatory only if the player is a resident of more than one town
** Nations are premium feature

Each chat channel has its own configuration section found in config.yml and can be edited individually.

Global chat has extra configuration option **override**. If set to true it will override vanilla chat. This will conflict with other chat plugins such as HeroChat, UltimateChat etc.

# Formatting

- Formating chat channel is done via _<tags>_
- For more informations check out https://docs.adventure.kyori.net/minimessage.html#format


## Placeholder API

If Placeholder api is installed you can reference any placeholder as <%PLACEHOLDER%>
