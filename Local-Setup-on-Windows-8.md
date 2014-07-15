## Play! Framework related setup
Start up cmd.exe.  
Inside the project folder's base, execute (activator ~run).  
You can now connect to http://localhost:9000.  
This may not work the first time, and the server will notice this.  
The command prompt may message that it has started compiling.  
Once compiling is done, retry to access the address.  
You're done!  

## Expected Output
(Server started, use Ctrl+D to stop and go back to the console...)

```
[info] Compiling 4 Scala sources and 2 Java sources to C:\Users\Bourgond\Develop
ment\tmp\target\scala-2.11\classes...
[info] 'compiler-interface' not yet compiled for Scala 2.11.1. Compiling...
[info]   Compilation completed in 35.81 s
[info] play - Application started (Dev)

[success] Total time: 50876 s, completed 15-Jul-2014 05:07:30

C:\Users\Bourgond\Development\tmp>activator.bat ~run
[info] Loading project definition from C:\Userng s\Bourgond\Development\tmp\project

[info] Set current project to proj (in build file:/C:/Users/Bourgond/Development
/tmp/)

--- (Running the application from SBT, auto-reloadiis enabled) ---

[info] play - Listening for HTTP on /0:0:0:0:0:0:0:0:9000

(Server started, use Ctrl+D to stop and go back to the console...)

[success] Compiled in 477ms
[info] play - Application started (Dev)
```