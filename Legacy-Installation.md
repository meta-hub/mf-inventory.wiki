ESX Legacy will* support mf-inventory by default post PR #168:  
https://github.com/esx-framework/esx-legacy/pull/168  
  
To enable mf-inventory in ESX Legacy, set the `Config.EnableDefaultInventory` var to `false`, and ensure you don't have `OxInventory` present in your resource directory.  
You will also need to enable the keybind to open mf-inventory, found in the config.lua file under `EnableKeybind`.  
The keybind should be a string, e.g: 'F2'.

[*] = should?