There are many ways to print variables in GDB.

### Manually

    {gdb) print variable
    (gdb) printf format-string variable

Check the inbuilt help

    (gdb) help print
    (gdb) help printf
    (gdb) help data  

### Automatically
#### To display a variable after each step:

    (gdb) display variable

### Using breakpoint hooks. [num] is the breakpoint number.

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

### (Gdb) info commands

    (gdb) info locals
    (gdb) info args
    (gdb) info variables

    (gdb) help info

Check out the docs for more info.....



