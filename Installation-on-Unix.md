# This guide should work on most/all Unix systems
ℹ️ Every change made to TazUO is automatically built on Mac, Ubuntu and Windows. [See here](https://github.com/bittiez/TazUO/actions)


# This is for build the project from scratch. You can download a pre-built version [here](https://github.com/bittiez/TazUO/releases/tag/AutoBuild)  
After downloading a pre-build you can run `bash ClassicUO` inside the TUO folder.  


## For Mac OS, courtesy of Pretzl  
Download and install Mono 6.12 from [mono-project.com](https://download.mono-project.com/archive/6.12.0/macos-10-universal/MonoFramework-MDK-6.12.0.199.macos10.xamarin.universal.pkg). Additional information can be found [here](https://www.mono-project.com/docs/getting-started/install/mac/).  

Clone TazUO:  
`git config --global url."https://".insteadOf git://`  
`git clone https://github.com/bittiez/TazUO.git --recursive`  

`cd TazUO/`  

`nuget restore`  

`dotnet build -c Release`  

`DYLD_LIBRARY_PATH=./bin/Release/osx/ mono ./bin/Release/ClassicUO.exe`  

This will create an empty `settings.json` file to edit with your uo and server info.  

## This guide was done using Ubuntu, you may need to change a few commands depending on your OS

### Install git && Clone TazUO
<details><summary>Build from source</summary>
`sudo apt install git` <-- Install git  


`mkdir TazUO && cd TazUO` <-- Create and enter TazUO folder  


For the next step you may have issues if you don't run this first: `git config --global url.https://.insteadOf git://`, but you can try without it if you'd like.  


`git clone https://github.com/bittiez/TazUO.git . --recursive` <-- Clone TazUO into current folder  


`sudo apt install dotnet-sdk-8.0` <-- Install dotnet  

`sudo apt install zlib1g-dev` <-- Install Zlib  

`dotnet build -c Release`  

`dotnet publish -c Release`
</details>

<details><summary>Download prebuilt</summary>
Download the Linux zip from the [autobuild releases](https://github.com/bittiez/TazUO/releases/tag/AutoBuild).

Extract wherever you'd like.

Open a terminal in that folder.
</details>

`sudo apt install mono-devel`  

Now we need to copy included dependency libraries to your installs location:  
| From Source | From Prebuilt release |
| ----------- | --------------------- |
| `sudo cp -a ./bin/Release/lib64/. ./bin/Release/` | `sudo cp ./lib64/. ./` |

Now TazUO is ready to go, start it via:  
| From Source | From Prebuilt release |
| ----------- | --------------------- |
| `mono ./bin/Release/ClassicUO.exe` | `mono ./ClassicUO.exe` |

Error about libsdl? -> `sudo apt install libsdl2-2.0-0`