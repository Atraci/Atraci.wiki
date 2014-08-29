**Before filing an issue ensure you go through this list of Frequently Asked Questions.**
**It aims to solve for common issues that may or may not be beyond Atraci's control.**

Q) Running Linux, I get an error "_error while loading shared libraries libudev.so.0 cannot open shared object file : no such file or directory_"

A) To fix the udev problem. The proper solution would be:

for 64 bit: `sudo ln -s /usr/lib/x86_64-linux-gnu/libudev.so /usr/lib/libudev.so.0`

OR

for 32-bit: `sudo ln -s /usr/lib/i386-linux-gnu/libudev.so /usr/lib/libudev.so.0`

 