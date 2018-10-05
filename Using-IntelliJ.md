IntelliJ is an IDE for Java development. You can import the `gemp-swccg` project, and it will help with code completion, compiling, etc.

## Importing the project

---todo---

## Setup IntelliJ to build artifacts (web.jar & web.zip):

With the `gemp-swccg` project open in IntelliJ:

1. View -> Tool Windows -> Maven Projects
2. Click arrow to expand `gemp-swccg` -> `Lifecycle`
3. Right click `install` and select `Execute After Build`

Now when you build the project, it will create the `web.jar` and `web.zip` artifacts in the `gemp-swccg-async/target/` directory. These can be run directly with the `./run-gemp.sh` command in the dev virtual machine.

## Debugging

The IntelliJ debugger can be configured to automatically connect to the java process running on the vagrant virtual machine. To do so, create a Remote run configuration:

### Setup

1. Run -> Edit Configurations...
2. Click the "+" in the upper left
3. Select the "Remote" option in the left-most pane
4. Choose a name (e.g. "GEMP Vagrant")
5. Change the "Host" to the VM IP: `192.168.50.94`. For all other values the defaults should be fine.
6. Click "OK" to save:
[[https://s3.amazonaws.com/swccg-adamanthil/intellij-remote-debugging.png]]

### Running in debug mode
1. Run GEMP normally (using `./run-gemp.sh` on the VM)
2. In IntelliJ, with your "GEMP Vagrant" configuration selected, click the bug icon in the upper right:

[[https://s3.amazonaws.com/swccg-adamanthil/intellij-debug-option.png]]

This will connect your IntelliJ debug session with the instance of GEMP running on your VM, allowing you to set breakpoints, track variable values, etc.



# Remote Debugging Info
Using IntelliJ's debugger, we are able to directly attach to the Java server running inside your Vagrant instance. This enables us to do some really cool things such as:
1. Set breakpoints in the code to make sure your lines are getting hit. (instead of adding tons of debug statements)
2. At any breakpoint, inspect variables in their 'live' state to see if variables are set to an expected value.
3. We can make changes to the code, and tell IntelliJ to "Reload Changed Classes". This allows us to change the code running on the Java server without having to start/top a game in-progress. you can literally change the code mid-game.

## Setting up Remote Debugging (detailed)
1. Open IntelliJ
2. Click Run -> Edit Configuration
3. Select the "+" on the left and select "Remote". Name this "RemoteDebugger" or something like that.
4. On the left, enter the following field values:

> Command line arguments for running remote JVM:
> -agentlib:jdwp=transport=dt_socket,server=y,suspend=n,address=*:5005

> Transport:
> Socket

> Debugger Mode:
> Attach

> Host:
> 192.168.50.94

> Port: 
> 5005

> Search sources using module's classpath:
> gemp-swccg-logic

5. Start the Java server normally inside your Vagrant instance (using the 'run-gemp.sh' script)
6. Set a breakpoint in your code by right-clicking just to the right of the line number in your source code file
7. Select Run -> Debug -> RemoteDebugger

Note:  In your console window, you should see the following output:
> Connected to the target VM, address: '192.168.50.94:5005', transport: 'socket'

8. The next time that piece of code runs, it should halt on the breakpoint that you set! You can hover over any variables to see their values.

9.  If you want to, you can make changes to the code.  After making these changes, do a build again. However, instead of killing and restarting the Java server, you instead can just go to Run -> Reload Changed Classes.  This will update the code that is currently running in the Java server and it will now be magically running your new code (no restart required).  This is super-useful for tweaking problematic code and not having to keep starting/stopping games