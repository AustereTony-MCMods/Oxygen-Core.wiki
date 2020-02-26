# Item Categories

Item categories are used to sort and list items in menus. Categories based on
tabs of creative inventory of the vanilla game and do not change dynamically.

Currently used:
- Shop
- Trade

Item categories are used as a filter for items in the trade menu and the sales history menu.

### Customization

Categories and subcategories are configured through the file "item_categories.json" located along the path 
".minecraft/config/oxygen/data/server/presets/core/item categories". For each category, a name and a set of 
subcategories are defined. For each subcategory, a name and a set of items are determined that will 
be displayed in it. To determine an item, its registration name is used, all other properties 
are ignored. As the name of categories/subcategories, you can use the final name (e.g. "Items"), 
or a localization key (e.g. "oxygen.category.items") for localization through lang files.

Structure:

![](https://github.com/AustereTony-MCMods/Oxygen-Core/blob/info/wiki/images/item_caegories_preset.png)

Regardless of the contents of the file, the category without filtering (named "All") will be created, 
it is used to display all available items. Also, subcategories without filtering will be added to 
each category to display all the items available for this category.

If you make changes to "item_categories.json", you must also update the version in 
"item_categories_version.txt". Version is determined as java long number, just increase 
it by one (1), this will ensure synchronization with clients.