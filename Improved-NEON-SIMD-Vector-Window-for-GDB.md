NEON SIMD Vector registers can be used for a lot of different data types and the GDB `tui reg vector` window simply displays every combination which does not make it easy to use. 

Using the Python API for GDB I have created a new Tui vector register window `vector` with the GDB command `vector`. which allows you to add only the vector registers you are interested in and being able to select the data type you want to see.

Download [vector.py](https://github.com/StevenLwcz/gdb-python/blob/main/vector.py) and see [NEON-SIMD-in-GDB-and-New-Vector-Register-Window](https://stevenlwcz.github.io/2022/03/24/NEON-SIMD-in-GDB-and-New-Vector-Register-Window.html) for more information.