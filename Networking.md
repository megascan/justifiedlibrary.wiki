Justified Networking or jNet is a Networking system with Built in Rate-limiting functionality and Anti-Exploit.
Notice: jNet is not currently capable of networking Entities, when networking entities use `ent:EntIndex()` and `Entity(buffer.yourvalue)`
to get the Entity again on the other end.

# Subscribing
Bellow are code snippets used for subscribing to Networks using jNet

## Server
```
// Name:  jnet.subscribe
// Realm: Server
// Sig:   jnet.subscribe(unique_identifier, function(ply (player), buffer (table), length (int), ratelimit_delay (int *)), sizelimit (int))

jnet.subscribe("YourAddon.Functionality", function(ply, buffer, net_len)
    // process the buffer table
end, 5)
```

## Client
```
// Name:  jnet.subscribe
// Realm: Client
// Sig:   jnet.subscribe(unique_identifier, function(buffer (table)))
// Unlike the server-side part this function does not have ratelimiting clientside.

jnet.subscribe("YourAddon.Functionality", function(buffer)
    // process the buffer table
end)
```

# Sending Data
Bellow are code snippets used for sending data to Networks using jNet

## Server
```
// Name:  jnet.send
// Realm: Server
// Sig:   jnet.send(unique_identifier, buffer (table), ply (single/table))
// The target can be player, {players} or nil which will broadcast the network

jnet.send("YourAddon.Functionality", {1,2,3,4}, ply)
```

## Client
```
// Name:  jnet.send
// Realm: Client
// Sig:   jnet.send(unique_identifier, buffer (table))

jnet.send("YourAddon.Functionality", {1,2,3,4})
```