##### Before filing an issue ensure you go through this list of Frequently Asked Questions. It aims to solve for common issues that may or may not be beyond Atraci's control.

#### 1. Running Linux, I get an error "_error while loading shared libraries libudev.so.0 cannot open shared object file : no such file or directory_"

To fix the udev problem. The proper solution would be:

for 64 bit: `sudo ln -s /usr/lib/x86_64-linux-gnu/libudev.so /usr/lib/libudev.so.0`

OR

for 32-bit: `sudo ln -s /usr/lib/i386-linux-gnu/libudev.so /usr/lib/libudev.so.0`

#### 2. Something went wrong and I can't play tracks or do anything in Atraci

We have encountered this problem before because its internal storage mechanism got broken without any reason accidentally. So if you don't care about data (playlist, history ... etc) and want to fix this quickly, you can
try to delete the whole *appdata* folder from the documentation here : https://github.com/rogerwang/node-webkit/wiki/App#datapath

This method may help but not 100% right, so please think twice before you delete the folder.