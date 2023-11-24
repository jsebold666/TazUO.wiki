# This guide should work on most/all Unix systems
ℹ️ Every change made to TazUO is automatically built on Mac, Ubuntu and Windows. [See here](https://github.com/bittiez/TazUO/actions)


## This guide was done using Ubuntu, you may need to change a few commands depending on your OS

### Install gh && Clone TazUO
ℹ️ This method will require a [GitHub](https://github.com/) account  

`sudo apt-get install git` <-- Install git  


`mkdir TazUO && cd TazUO` <-- Create and enter TazUO folder  


For the next step you may have issues if you don't run this first: `git config --global url.https://.insteadOf git://`, but you can try without it if you'd like.  


`git clone https://github.com/bittiez/TazUO.git . --recursive` <-- Clone TazUO into current folder  


`sudo apt-get install dotnet-sdk-6.0` <-- Install dotnet  


`dotnet builld -c Release`  


`dotnet publish -c Release`  


`sudo apt-get install mono-runtime`


Now TazUO is ready to go under `TazUO/bin/dist/` -> `ClassicUO.exe` via `mono bin/dist/ClassicUO.exe`


Error about libsdl? -> `sudo apt-get install libsdl2-2.0`