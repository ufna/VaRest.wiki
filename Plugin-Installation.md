## Installation notes

Instructions below are written for **pre-compiled version** usage.

If you want to build the plugin from source code, and have no experience about it, please check the official [Plugins](https://docs.unrealengine.com/latest/INT/Programming/Plugins/index.html) documentation or [An Introduction to UE4 Plugins](https://wiki.unrealengine.com/An_Introduction_to_UE4_Plugins) wiki article.

**OR** you can follow this simple advice - just clone VaRest project into _YOUR_PROJECT/Plugins/VaRestPlugin_ folder instead of downloading pre-compiled version and follow the futher instructions.


### Install binaries

1. Download the **plugin binaries** for the latest release.
1. Copy **Plugins** folder from binaries archive **exactly** to your project directory.

**Binaries archive contains source code too - it's required to package projects**

### Turn on the plugin

1. Open **DefaultEngine.ini**
1. In **[Plugins]** section add: `+EnabledPlugins=VaRestPlugin`

![](http://i.gyazo.com/1604a7a248bcd937549764dbcdb83e2a.png)

## Add to dependencies

To force the plugin be linked to your project on shipping build you should add it to the `PrivateDependencyModuleNames` section of **YourProject.Build.cs**.

![](http://i.gyazo.com/281166e4973269317044121a0fff377b.png)

## Enjoy the plugin

That's all, you've got the power. Now you can use the VaRest components in your project!
