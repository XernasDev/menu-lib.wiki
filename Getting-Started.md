# Getting Started

## Installation

First, you have to install it, you can use **Maven** or the **[release](https://github.com/Xernas78/menu-lib/releases/tag/1.1.0)**

### Maven:

Clone the GitHub repo<br/>
`git clone https://github.com/Xernas78/menu-lib.git`<br/>
Then install it as a _local Maven repository_ using<br/>
`maven install`<br>
Now you just have to add this to your pom.xml file : <br/>
```java
<dependency>
   <groupId>dev.xernas</groupId>
   <artifactId>MenuLib</artifactId>
   <version>1.1.0</version>
</dependency>
```

### Release:

Just add the jar file to the project :)

**Congratulations ! You have now installed the library**

## Set Up

To use it you now have to connect the library to your plugin, you just have to use ```MenuLib.init(JavaPlugin plugin)```

Here is an example of the Main class:
```java
package dev.xernas.menulibtests;

import dev.xernas.menulib.MenuLib;
import org.bukkit.plugin.java.JavaPlugin;

public final class MenuLibTests extends JavaPlugin {

    @Override
    public void onEnable() {
        MenuLib.init(this);
    }

    @Override
    public void onDisable() {

    }
}
```

**You are now ready to create Menus !**

## Creating Menus

