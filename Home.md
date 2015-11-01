Welcome to the VaRest wiki!

Lastest release: **[1.1-r11](https://github.com/ufna/VaRest/releases/tag/1.1-r11)** (1 November 2015)<br>
Binaries compiled for: **Unreal Engine 4.9.2**<br>
Supported engine versions: **UE 4.7-4.10**

### Installation notes

Download the binaries from [latest release](https://github.com/ufna/VaRest/releases/tag/1.1-r11) and extract them to your project's home directory. Don't miss to [turn on the plugin](http://gyazo.com/50a85c23f4c1ca2bbb5f481fcef3cbde).

Check the [[Plugin Installation|Plugin-Installation]] article to get detailed description how to install the plugin (it's a common plugin setup steps).

### Supported plarforms

Plugin was tested and proved to work on following platforms:
* Windows
* Mac (OSX)
* Linux
* HTML5
* iOS
* Android

### How To Use

To get the key ideas and usage examples check the [[Plugin Usage|Plugin-Usage]] article.

### Additional notes

Currently plugin supports almost all Engine built-in Json features. If you found that you can't handle some Json - write me, and I'll take a look what can I do to improve the plugin.

**Attn.!** In case of arrays "value return" is used to return the function result.

### Self-signed certificates and http on Android

There are two ways to enable connection to servers with untrusted certificates (that is blocked by default):
 1. Apply in your project code: _FCurlHttpManager::CurlRequestOptions.bVerifyPeer = false;_
 1. In the Project Settings dialog, look in the Engine - Network section for Libcurl Verify Peer checkbox. Try turning it off and see if it works.

Btw on iOS its required to use trusted connection settings.