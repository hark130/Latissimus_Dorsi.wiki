## nosig

### NAME

	nosig.exe - invoke a utility immune to all possible signals

### SYNOPSIS

	nosig.exe utility [argument...]

### DESCRIPTION

nosig.exe will execute a utility with its given arguments and 'shield' that utility from all signals except SIGKILL and SIGSTOP (which can not be ignored).

redirect_bin_output will provide the user feedback on usage and error conditions during it's execution.

Two log files will be created during the execution of a binary: "output" and "errors".  Depending the executable's output, any of the files may be empty.  The log filenames are created with three main criteria: date/time stamp, binary name, type of output.  The log filenames will be prepended with a date/time stamp.  The name of the executable will also be included in the log file names.  Finally, stdout will be redirected into the "output" file and stderr will be redirected into the "errors" file.  The filenames will follow this general format:
```YYYYMMDD-HHMMSS-wrapped_bin-output.txt```
-or-
```YYYYMMDD-HHMMSS-wrapped_bin-errors.txt```

If you experience errors and wish to see more ERROR output, uncomment the "HARKLE_DEBUG" MACRO in "./3-Internals/Harklerror.h", build with Make, and run it again.

### COMPILATION

```make redirect_bin_output```

### EXAMPLE

```$ ./redirect_bin_output.exe /bin/ls -l ~/Documents```

/// ADD ACTUAL OUTPUT LATER ///

### NOTES

* You may need to include a relative or absolute path to the binary being "wrapped"
* No support for ```sudo``` as of yet
* Log files are created with permissions 664

### BUGS

* CLAMPS believes that there is a race condition to edit the output files if the same process is at the same exact time.  In the situation that both of these processes want to write to the same filename, they'll mix up output within the file itself.  Solution?  File lock or include the PID in the filename.