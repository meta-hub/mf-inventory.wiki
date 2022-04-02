ESX Legacy will* support mf-inventory by default post PR #179:  
https://github.com/esx-framework/esx-legacy/pull/179
  
To enable mf-inventory in ESX Legacy, set the `Config.EnableDefaultInventory` var to `false`, and ensure you don't have `OxInventory` present in your resource directory.
Enable the keybind to open mf-inventory, found in the config.lua file under `EnableKeybind`.  
The keybind should be a string, e.g: 'F2'.
Set the bool `UsingESXLegacy` to `true` inside the `config.lua` file of mf-inventory.
Ensure other default install steps are followed (import SQL file, ensure dependencies installed, etc).

[*] = should?