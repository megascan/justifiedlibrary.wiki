# Justified Networking
Justified Networking or jNet is a Networking system with Built in Rate-limiting functionality and Anti-Exploit.


### Subscribing to a network (similar to **net.Receive**)
```
// Name:  jnet.subscribe
// Realm: Server
// Sig:   jnet.subscribe(unique_identifier, function(ply (player), buffer (table), length (int), ratelimit_delay (int *)), sizelimit (int))

jnet.subscribe("YourAddon.Functionality", function(ply, buffer, net_len)
    // process the buffer table
end, 5)
```

```
// Name:  jnet.subscribe
// Realm: Client
// Sig:   jnet.subscribe(unique_identifier, function(buffer (table)))
// Unlike the server-side part this function does not have ratelimiting clientside.

jnet.subscribe("YourAddon.Functionality", function(buffer)
    // process the buffer table
end)
```