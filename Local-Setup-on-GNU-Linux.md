## Play! Framework related setup
Start up the local terminal (ctrl-alt-T). Or use ttyx (ctrl-alt-F[1-9]).  
Inside the project folder's base, execute (activator ~run).  
You can now connect to http://localhost:9000.  
This may not work the first time, and the server will notice this.  
The command prompt may message that it has started compiling.  
Once compiling is done, retry to access the address.  
You're done!  

## Expected Output
```
[info] Loading project definition from /home/user/webkom-play/project
[info] Set current project to proj (in build file:/home/user/webkom-play/)

--- (Running the application from SBT, auto-reloading is enabled) ---

[info] play - Listening for HTTP on /0:0:0:0:0:0:0:0:9000

(Server started, use Ctrl+D to stop and go back to the console...)

[success] Compiled in 1s
```