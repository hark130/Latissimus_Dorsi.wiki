## nosig

### NAME

	nosig.exe - invoke a utility immune to all possible signals

### SYNOPSIS

	nosig.exe utility [argument...]

### DESCRIPTION

nosig.exe will execute a utility with its given arguments and 'shield' that utility from all signals except SIGKILL and SIGSTOP (which can not be ignored).

The nosig.exe binary shall invoke the utility named by the utility operand with arguments supplied as the argument operands. At the time the named utility is invoked, all signals except SIGKILL and SIGSTOP signal shall be set to be ignored.

If you experience errors and wish to see more ERROR output, uncomment the "HARKLE_DEBUG" MACRO in "Latissimus_Dorsi/3-Internals/Harklerror.h", build with Make, and run it again.

### COMPILATION

1. ```git clone https://github.com/hark130/Latissimus_Dorsi.git```
2. ```cd Latissimus_Dorsi```
3. ```make nosig```

### EXAMPLE

**NOTE:** Waiting.exe is merely an infinite while-loop printing a '.' every second.

```$ ./nosig.exe Waiting.exe```

```Waiting..........^C....^Z.^Z.^C...^X..........```

```$ ps -ef | grep Waiting.exe ```

```joe       5294  4066  0 19:33 pts/5    00:00:00 Waiting.exe ```

```$ kill -2 5294```

```Waiting..........^C....^Z.^Z.^C...^X..................................```

```$ kill -9 5294```

```Waiting..........^C....^Z.^Z.^C...^X.......................................[1]+  Killed [...] ./Waiting.exe```

```Killed```

```$ ```

### NOTES

* This utility was inspired by [nohup](https://linux.die.net/man/1/nohup)
* You may need to include a relative or absolute path to the binary being "wrapped"
* Works with ```sudo ./nosig.exe ...```.  Resulting kill commands require ```sudo```.  The resulting processes, both ```sudo ./nosig.exe ...``` and ```./nosig.exe ...``` only respond to signals 9 and 19 as advertised.
* Does not support other 'wrapping' commands like ```sudo```.  E.g., ```./nosig.exe sudo ./Waiting.exe``` will fail when nosig attempts to verify a binary named "sudo" exists.

### BUGS

* None identified