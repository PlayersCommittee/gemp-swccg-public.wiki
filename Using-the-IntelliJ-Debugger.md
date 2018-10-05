# Remote Debugging
Using IntelliJ's debugger, we are able to directly attach to the Java server running inside your Vagrant instance. This enables us to do some really cool things such as:
1. Set breakpoints in the code to make sure your lines are getting hit. (instead of adding tons of debug statements)
2. At any breakpoint, inspect variables in their 'live' state to see if variables are set to an expected value.
3. We can make changes to the code, and tell IntelliJ to "Reload Changed Classes". This allows us to change the code running on the Java server without having to start/top a game in-progress. you can literally change the code mid-game.

## Setting up Remote Debugging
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

