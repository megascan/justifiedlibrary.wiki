# Coding Standards with Justified Library

When coding using this library, it's important to follow these guidelines in order to avoid problems.

# Addon Structure
When making an addon follow this structure, to ensure no issues arise.

If you are following this structure you can 100% ensure the entirety of the Library is fully loaded and ready for use.

```
📁Addons
 └📁YourAddon
   └📁lua
     └📁jlib
       └📁extensions
         └📁servername/creator
           └📁addon_name
             └📄sv_server_file.lua
             └📄sh_shared_file.lua
             └📄cl_client_file.lua
```

# Loading Order
The library automatically loads `.lua` files that start with `sv_`, `sh_`, `cl_` in the same order.
this operation is recursive meaning, if you want to delay execution you need to add another folder, you wont really need this though.
With the default structure, by the `extensions` folder, the entire library is executed and all of the functions are available.