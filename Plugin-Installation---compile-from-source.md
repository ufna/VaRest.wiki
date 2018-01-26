Building Plugin from source
1)	Create a new C++ basic project called – VarestBuild (doesn’t really matter, you’
2)	Close unreal
3)	Create folder ~\Unreal Projects\varestBuild\Plugins
4)	Download the github repository as a zip and extract the contents to the folder you just created.
5)	Load unreal
6)	You will be prompted to rebuild a plugin from source and it will list the VaREST plugin, press yes
7)	Once build is complete verify that it was successful by checking the plugin explorer. (edit > plugins) check that the build version matches that in the file you downloaded.
8)	Close unreal,
9)	If you have already installed the plugin from the marketplace:
a.	Navigate to:
b.	C:\Program Files\Epic Games\UE_4.18\Engine\Plugins\Marketplace\VaRestPlugin
c.	Empty the contents of the folder.
10)	If you have NOT installed the plugin from the marketplace:
a.	Create the following folder: 
C:\Program Files\Epic Games\UE_4.18\Engine\Plugins\Marketplace\VaRestPlugin
11)	Copy the contents of ~\Unreal Projects\varestBuild\Plugins\Varest-develop to the empty folder
12)	Open unreal and you can now enjoy the newest build of the plugin.
13)     Delete the project you created earlier ~\Unreal Projects\varestBuild
