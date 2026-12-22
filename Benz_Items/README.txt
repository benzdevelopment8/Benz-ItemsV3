Benz usable items V2 | 1,594 inventory entries
Source and image credit: Benz
https://github.com/Benz-Developement-FiveM/benz-useableitemsV2/tree/2afcd01143c9305e7106636e1d70c8dc1b6a68ef

Back up your inventory and database. Choose one option. Compare Item_List.csv with existing IDs before merging. Keep existing definitions and images for conflicts unless you intend to replace them. Lua snippets go inside the table before its closing brace. Do not replace the entire file.

QB-Core with qb-inventory
Merge QB_Core.lua into QBShared.Items in qb-core/shared/items.lua. Copy the contents of images into qb-inventory/html/images.

Qbox or ESX with ox_inventory
Merge Qbox_ox_inventory.lua inside the return table in ox_inventory/data/items.lua. Copy the contents of images into ox_inventory/web/images. Skip SQL for this option.

ESX Legacy with database items
Check for name, label, weight, rare and can_remove columns. Import ESX_Legacy.sql with HeidiSQL. INSERT IGNORE skips existing names when name has a unique index. Review warnings. Copy icons to your inventory UI's image folder. Standard SQL does not define stacking or callbacks.

Restart the server after installation. Test an item with your admin inventory menu.
These are definitions only. Register use handlers, effects and animations separately. Check any existing scripts against the CSV for normalized IDs (lowercase, + becomes _plus, repeated filenames use suffixes). QB useable flags alone do not provide effects.
Metadata uses the repository's newer QB list by item name. Defaults in the CSV indicate inferred labels, weight 100, stackable, close on use, no QB use flag. Review weights for your economy.
