There are many ways to print variables in GDB.

## Manually

    {gdb) print variable
    (gdb) printf format-string variable

Check the inbuilt help

    (gdb) help print
    (gdb) help printf
    (gdb) help data  

## Automatically
#### To display a variable after each step:

    (gdb) display variable

#### Using breakpoint hooks. 
The `(gdb) command` allows you to execute any set of GDB commands once a break point has been hit. [num] is the gdb breakpoint number it allocates when a breakpoint is set.

    (gdb) command [num]
    (gdb) print variable
    (gdb) end

Display all break point information:

    (gdb) info break

#### After a specified gdb command has been executed 

For example after each step (similar to display but you can add other gdb command)

    (gdb) define hook-step
    (gdb) print /x variable
    (gdb) printf format-string variable
    (gdb) info locals
    (gdb) end

#### Add a hook to any gdb command by

    (gdb) define hook-[gdb-command]

## Info Commands
Print out groups of variables.

    (gdb) info locals
    (gdb) info args
    (gdb) info variables

    (gdb) help info
    (gdb) help info variables

Check out the [Gdb documentation](https://sourceware.org/gdb/onlinedocs/gdb/Data.html#Data) for more information.


