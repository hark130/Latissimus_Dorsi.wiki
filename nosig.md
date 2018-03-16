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

```$ ./nosig.exe ADD EXAMPLE UTILITY LATER```

/// ADD ACTUAL OUTPUT LATER ///

### NOTES

* This utility was inspired by [nohup](https://linux.die.net/man/1/nohup)
* You may need to include a relative or absolute path to the binary being "wrapped"
* No support for ```sudo``` as of yet (VERIFY THIS LATER)

### BUGS

* None identified