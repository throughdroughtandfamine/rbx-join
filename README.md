# rbx-join

One page that opens Roblox on an exact server, for the Discord bot's **Join** buttons.

Roblox ignores the server in its web links, and Discord buttons can only open web links, so the bot links here with `?placeId=…&gameInstanceId=…` and this page forwards to `roblox://experiences/start?…`, which joins that exact server. It checks both IDs first and sends nothing anywhere else.
