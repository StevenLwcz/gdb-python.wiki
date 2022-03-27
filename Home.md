Welcome to the gdb-python wiki!

Gdb added a Python API to allow you to access GDB internals in a programmable way [https://sourceware.org/gdb/onlinedocs/gdb/Python-API.html#Python-API Python API]. I've been exploring this to help improve the experience when debugging ARM assembler.

The docs are not the easiest to get your head around and various Youtube videos and blogs have helped me develop the Python Scripts in this repository. Also just some hard hacking and experimenting.

I'm particularly pleased about the general register [general.py](https://github.com/StevenLwcz/gdb-python/blob/main/general.py) and vector register [vector.py](https://github.com/StevenLwcz/gdb-python/blob/main/vector.py) windows for the Tui. Especially helpful in AArch64 where I can understand they want to display all options in the default TUI register window. but it is too busy. So now you can tailor the register windows to just the handful of registers you need to be focused on.

I had this aim with the info general/single/double command but with the TUI windows I think this has been superseded. However the info version just may still useful for a quick ad hoc display of registers not in the main view. They also provide info about the Arm ABI so a handy near by reference. Plus in any project you have to start small and slowly work your way up.

I rewrote aarch64pp.py and armv8-app.py because they just contained a lot of duplication and when adding new features like window scrolling I was just going to duplicate more code. So the TUI side now resides in general.py. I may create a consolidated version for the info commands which works with both architectures.

I also may branch out to x64 assembler.

I'm also developing my own 'assembler project' in a private repository, so being able to tailor gdb in this way has been enormously helpful. The people behind gdb I feel definitely have passion and vision for this debugger.

