# Menus

So this library is for creating menus right? So here we are! We are going to create menus

Menus are GUIs based on the Bukkit inventory system, there are two types of them, the simple [Menu](https://github.com/Xernas78/menu-lib/wiki/Menus#menu) and the [Paginated Menu](https://github.com/Xernas78/menu-lib/wiki/Menus#paginated-menu)

- If you want to make a simple one-page menu, for example, a game selection menu, use the simple [Menu](https://github.com/Xernas78/menu-lib/wiki/Menus#menu)
- If you want to make a menu with a varying number of pages, for example, a player selection menu, use the [Paginated Menu](https://github.com/Xernas78/menu-lib/wiki/Menus#paginated-menu)

## Menu

You can use this Menu for multiple things like a /sell GUI, a staff-only GUI with the permission system, and many other things. This type of Menu is a simple menu with one page, you can put a maximum of 54 items inside

### Create a Menu

We already saw how to create a Menu on the [Getting Started](https://github.com/Xernas78/menu-lib/wiki/Getting-Started#creating-menus) page, go check it out!

### How does it work?

The Menu is an abstract class with multiple methods that other classes can override, here is the Menu class:
```java
public abstract class Menu implements InventoryHolder {

    private final Player owner; // Getting the owner is important

    public Menu(Player owner) {
        this.owner = owner;
    }

    @NotNull
    public abstract String getName();
    @NotNull
    public abstract InventorySize getInventorySize();

    public String getPermission() { // You can override permission methods, it's just not required.
        return null;
    }
    public String getNoPermissionMessage() {
        return "";
    }

    public abstract void onInventoryClick(InventoryClickEvent e); // This event is fired when we click on the menu

    @NotNull
    public abstract Map<Integer, ItemStack> getContent(); // This method gets the entire content of the menu in a map

    public final void open() { // Just opens the inventory
        if (getPermission() != null && !getPermission().isEmpty()) {
            if (!owner.hasPermission(getPermission())) {
                owner.sendMessage(getNoPermissionMessage());
                return;
            }
        }
        Inventory inventory = getInventory();
        getContent().forEach(inventory::setItem); // Fills the inventory with the content of the getContent() method
        owner.openInventory(inventory);
    }

    public final Map<Integer, ItemStack> fill(Material material) { // Util (Can't override)
        Map<Integer, ItemStack> map = new HashMap<>();
        for (int i = 0; i < getInventorySize().getSize(); i++) {
            ItemStack filler = ItemUtils.createItem(" ", material);
            map.put(i, filler);
        }
        return map;
    }

    public final boolean isItem(ItemStack item, String itemId) { // Util
        PersistentDataContainer dataContainer = Objects.requireNonNull(item.getItemMeta()).getPersistentDataContainer();
        if (dataContainer.has(MenuLib.getItemIdKey(), PersistentDataType.STRING)) {
            return Objects.equals(dataContainer.get(MenuLib.getItemIdKey(), PersistentDataType.STRING), itemId);
        }
        return false;
    }

    public final void back() { // Util
        Menu lastMenu = MenuLib.getLastMenu(owner);
        lastMenu.open();
    }

    @NotNull
    @Override
    public final Inventory getInventory() { // I advise you to not call this method, you don't need it
        return Bukkit.createInventory(this, getInventorySize().getSize(), getName());
    }

    public final Player getOwner() {
        return owner;
    }
}
```

To call the `onInventoryClick` method, I used a small trick, I implemented `InventoryHolder` in the class so it was considered as an inventory holder by bukkit, so in the main class of the lib (`MenuLib`), I could listen for the event and call it:

```java
@EventHandler
public void onInventoryClick(InventoryClickEvent e) {
    if (e.getInventory().getHolder() instanceof Menu menu) {
        e.setCancelled(true);
        if (e.getCurrentItem() == null) {
            return;
        }

        menu.onInventoryClick(e);
        // Some other things we can see later
    }
}
```

Note: If you want the items in the menu to be pickable, just do `e.setCancelled(false)` in the `onInventoryClick` method

For a more detailed idea of how it works, I'd recommend just looking at the code

### Utilities

As we've seen earlier, there are a lot of util methods, so we are going to take a look at them, we are also going to take a look at util classes like ItemUtils or InventorySize tho we are going to save the [ItemBuilder](https://github.com/Xernas78/menu-lib/wiki/Item-Builder) for later.

**Menu class**:

```java
fill(material)
```
The fill method is used to fill an inventory with a certain filler material, it is useful for almost all GUIs just to fill space.

```java
isItem(item, itemId)
```
The isItem method is used to verify if a certain item uses this id, this id can be set using the [ItemBuilder](https://github.com/Xernas78/menu-lib/wiki/Item-Builder).

```java
back()
```
The back method is used to get back to the previous menu you were on, it can be used in a lot of cases.

**ItemUtils class**

I'm probably going to add other things to this class in future updates.

```java
createItem(String name, Material material)
```
Can create a simple ItemStack with a name, used for little menu items that aren't important, for more important items, use the [ItemBuilder](https://github.com/Xernas78/menu-lib/wiki/Item-Builder) class.

```java
isItem(item, itemId)
```
The same as the Menu class one, probably going to replace it.

**InventorySizes**

In this class, there are all the possible inventory sizes for the menus, so here they are:
- **SMALLEST**: 9
- **SMALL**: 18
- **NORMAL**: 27
- **LARGE**: 36
- **LARGER**: 45
- **LARGEST**: 54

## Paginated Menu

### Create a Paginated Menu

### How does it work?

### Utilities

It has all the utilities of the Menu 