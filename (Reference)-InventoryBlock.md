# Overview
``InventoryBlock`` is the interface. It allows you to create GUI for your block.
| Methods |
|---|
| [``getInputSlots``](https://github.com/nahkd123/Slimefun-Addon-Tutorial/wiki/(Reference)-InventoryBlock#int-getinputslots) |
| [``getOutputSlots``](https://github.com/nahkd123/Slimefun-Addon-Tutorial/wiki/(Reference)-InventoryBlock#int-getoutputslots) |
| [``createPreset``](https://github.com/nahkd123/Slimefun-Addon-Tutorial/wiki/(Reference)-InventoryBlock#void-createpresetslimefunitem-string-consumerblockmenupreset) |
## Methods
### ``int[]``: getInputSlots()
#### Return
Array of ``int``, which are slots that's used as input slot. Slimefun uses this information for cargo system.

### ``int[]``: getOutputSlots()
#### Return
Array if ``int``, which are slots that's used as output slot. Slimefun uses this information for cargo system.

### ``void``: createPreset(``SlimefunItem``, [``String``, ]``Consumer<BlockMenuPreset>``)
#### ``SlimefunItem``: item
The item to apply preset. If you're implementing this to your class, this should be ``this``
#### (optional) ``String``: title
The title of the inventory
#### ``Consumer<BlockMenuPreset>``: consumer
The consumer, a.k.a the method