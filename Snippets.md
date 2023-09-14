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

# SQL Integration with jlib

The SQL module in jlib (`jlib.SQL`) provides functionality to set up, connect, and interact with a MySQL database using the `mysqloo` library. It streamlines the process of querying, table creation, and data escaping in a MySQL database environment.

## Configuration

Before using the module, set the following configurations as per your MySQL database details:

* `jlib.SQL.Host`: Database host. Defaults to an empty string.
* `jlib.SQL.Username`: Database username. Defaults to an empty string.
* `jlib.SQL.Password`: Database password. Defaults to an empty string.
* `jlib.SQL.Database`: Name of the database. Defaults to an empty string.
* `jlib.SQL.Port`: Port number for the database connection. Defaults to `3306`.

## Connection Handling

Upon setting up the connection configurations, `jlib.SQL` attempts to connect to the specified MySQL database.

* **On Successful Connection**: The module will print a success message in the console and run the `jlib.SQL.CreateDatabases` hook. This allows for custom actions to be executed upon a successful database connection.

  ```lua
  hook.Add("jlib.SQL.CreateDatabases", "YourFunctionIdentifier", function()
      -- Your code here
  end)
  ```

* **On Connection Failure**: The module will print an error message with the reason for the failure.

## Functions

### jlib.SQL.Query(query, func, singleRow)

Executes a specified SQL query on the connected MySQL database.

**Parameters**:

* `query`: The SQL query string to execute.
* `func` (optional): A callback function that processes the data from the query. If `singleRow` is true, only the first row of the result is passed to the function.
* `singleRow` (optional): Boolean flag. If true, only the first row of the result will be processed.

### jlib.SQL.CreateTables(tableName, sqlLiteQuery, mySqlQuery)

Creates a table in the connected MySQL database if it doesn't exist.

**Parameters**:

* `tableName`: Name of the table to be created or validated.
* `sqlLiteQuery`: The SQLite query string.
* `mySqlQuery` (optional): The MySQL query string. If not provided, `sqlLiteQuery` is used.

### jlib.SQL.Escape(text)

Escapes the provided text to make it safe for use in SQL queries.

**Parameters**:

* `text`: The string to be escaped.

**Returns**: The escaped string.

## Alias

For convenience, an alias `jQuery` has been provided to `jlib.SQL` for easier reference in code.

## Response:
# Notifications

The `sv_notifications.lua` module, specifically designed for the server side (`Realm: Server`), offers a robust solution for networking messages from the server directly to the client. Apart from basic messaging, it also supports sending colors alongside the messages, which can be helpful in differentiating and emphasizing specific parts of the messages. This module is perfect for broadcasting server messages to all players or for sending individual notifications to specific clients.

**Date Created**: 07/03/2021 - 1:44 PM

## meta:jlib\_message(...)

```lua
function meta:jlib_message(...)
```

Sends a notification message directly to the client associated with the given player instance.

**Usage**:

* `...`: The message content you wish to send. It can accept multiple arguments, including colors, which will be automatically applied to the subsequent text arguments until another color is specified.

**Examples**:

1. Sending a basic welcome message:

```lua
playerInstance:jlib_message("Welcome to the server!")
```

2. Sending a colorful welcome message:

```lua
playerInstance:jlib_message(Color(255,0,0), "Welcome ", Color(0,255,0), "to the server!")
```

## jlib.broadcast(...)

```lua
function jlib.broadcast(...)
```

Broadcasts a notification message to all connected clients.

**Usage**:

* `...`: The message content you wish to broadcast. It can accept multiple arguments, including colors, which will be automatically applied to the subsequent text arguments until another color is specified.

**Examples**:

1. Announcing server maintenance:

```lua
jlib.broadcast("Server maintenance starts in 10 minutes. Please save your progress.")
```

2. Colorful server announcement:

```lua
jlib.broadcast(Color(255,0,0), "Attention: ", Color(255,255,255), "Server maintenance", Color(0,255,0), " starts in 10 minutes. ", Color(255,255,0), "Please save your progress.")
```

With the added support for colors, this module not only simplifies server-to-client communications but also enhances the user experience by making the messages more visually engaging.