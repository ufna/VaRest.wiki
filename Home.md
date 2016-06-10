Welcome to the VaRest wiki!

* Lastest release: **[1.1-r13](https://github.com/ufna/VaRest/releases/tag/v1.1-r13)** (3 May 2016)
* **Unreal Marketplace**: [https://www.unrealengine.com/marketplace/varest-plugin](https://www.unrealengine.com/marketplace/varest-plugin)
* Supported engine versions: **UE 4.11-4.12**

### Installation notes

Download the binaries from [latest release](https://github.com/ufna/VaRest/releases/tag/1.1-r12) and extract them to your project's home directory. Don't miss to [turn on the plugin](http://gyazo.com/50a85c23f4c1ca2bbb5f481fcef3cbde).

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

There are few ways to enable connection to servers with untrusted certificates (that is blocked by default):
 1. Apply in your project code: _FCurlHttpManager::CurlRequestOptions.bVerifyPeer = false;_
 1. In the Project Settings dialog, look in the Engine - Network section for Libcurl Verify Peer checkbox. Try turning it off and see if it works.

### Non-trusted connections (http) on iOS

Thanks to **Joe Conley** with this how-to.

_It's not the easiest to use interface, but in the Project Settings' iOS section, there is a section for "Additonal Plist Data", and one of the things you can add there are "NSExceptionDomains" which allow you to specify which sites you want to allow insecure (non-Https) connections to on iOS. You have to add it in the XML plist format, and the editing experience is not great, but it's possible._

![](https://i.gyazo.com/551329d49b15626166ae14457256c390.png)

_I think probably that field should at least have a multi-line text entry box to make it a less difficult experience, but at least it should be possible. In total, it should look like this:_

```xml
<key>NSAppTransportSecurity</key>
<dict>
    <key>NSExceptionDomains</key>
		<dict>
			<key>test.com</key>
			<dict>
				<key>NSExceptionAllowsInsecureHTTPLoads</key>
					<true/>
				<key>NSIncludesSubdomains</key>
					<true/>
			</dict>    
		</dict>
</dict>\n
```

Another way is described by @saccomat at [issue #63](https://github.com/ufna/VaRest/issues/63#issuecomment-219857770):

> I had to put this string in the "additional plist data" inside projects settings / ios/ to let it work NSAppTransportSecurityNSAllowsArbitraryLoads\n