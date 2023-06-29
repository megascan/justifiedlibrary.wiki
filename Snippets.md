# Fonts
The `fonts.lua` module provides a simple and efficient way to dynamically cache fonts. It allows you to create and use custom fonts in your client-side code. Here's an overview of the available functions:

### Font(fS, fF, fW)
```lua
function jlib.fonts.Font(fS, fF, fW)
```
This function creates a font with the specified parameters and returns its unique identifier. It takes the font size (`fS`), font name (`fF`), and font weight (`fW`) as parameters. The font weight is optional and defaults to 500 if not provided. The function caches the font internally to improve performance and avoid redundant font creation.

### FontSurface(t, fI)
```lua
function jlib.fonts.FontSurface(t, fI)
```
This function sets the current font for drawing operations to the font identified by `fI` and returns the size of the specified text (`t`) when rendered with that font. It allows you to measure the width and height of text using a specific font without actually drawing it on the screen. This function is useful for layout calculations or positioning elements based on text dimensions.

It's important to note that the `fonts.lua` module should be used on the client-side (`Realm: Client`) as it relies on client-side functions for font creation and manipulation.

To use the module, include the `fonts.lua` file in your project and access its functions through the `jlib.fonts` namespace.

Example usage:
```lua
-- Create a font with size 20, font name "Arial", and weight 500
local fontId = jlib.fonts.Font(20, "Arial", 500)

-- Get the size of the text "Hello World" when rendered with the created font
local textWidth, textHeight = jlib.fonts.FontSurface("Hello World", fontId)
```

This module provides a convenient way to manage and reuse fonts in your client-side code, improving performance and simplifying font handling.

# Networking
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