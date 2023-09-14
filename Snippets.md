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

# Materials

The `materials.lua` module, exclusive to the client side (`Realm: Client`), is designed to simplify the process of creating live materials by leveraging the HTTP library. This is particularly useful when you need to fetch materials on-the-fly, ensuring up-to-date resources for your application.

**Date Created**: 07/08/2021 - 11:00 AM

## MATERIALS.Material(matName)

```lua
function MATERIALS.Material(matName)
```

Fetches a cached material instance given its name (`matName`). If the requested material is not found in the cache, it returns a default 'error' material.

**Parameters**:

* `matName`: The name of the material.

**Returns**: The material instance or a default 'error' material if not found.

## MATERIALS.CreateMaterial(matName, addOn, matUrl, matArgs)

```lua
function MATERIALS.CreateMaterial(matName, addOn, matUrl, matArgs)
```

Initializes and caches a material instance, either by retrieving it from a local cache or by downloading it from a given URL.

**Parameters**:

* `matName`: The name of the material.
* `addOn`: The name of the add-on requesting the material instance.
* `matUrl`: The URL to fetch the material if it's not already cached.
* `matArgs` (optional): Additional arguments for the material, defaults to "smooth" if not provided.

This function checks for a locally cached version of the material. If it exists and is valid, it directly uses it. If not, the material is fetched from the given URL, stored locally, and then added to the cache.

## Custom Hooks and Commands

To ensure the efficiency of the `jlib_reloadmaterials` command, developers should register their custom hook named `jlib.downloadResources` and make calls to `MATERIALS.CreateMaterial` within that hook. This design pattern makes sure that when the command is executed, all necessary resources are fetched and reloaded appropriately.

**Example**:

```lua
hook.Add("jlib.downloadResources", "YourAddonName.DownloadMaterials", function()
    MATERIALS.CreateMaterial("yourMaterialName", "YourAddonName", "http://yourmaterialurl.com/material.png")
end)
```

This pattern ensures that your resources are always kept up-to-date and can be reloaded easily whenever required. By standardizing this approach, it's easier to manage and maintain resources across different add-ons and functionalities.

Remember, the `materials.lua` library streamlines material handling by either fetching resources live over the web or using cached versions, ensuring a balanced blend of performance and up-to-dateness. Make sure to utilize the provided functionalities correctly to maximize its benefits.
