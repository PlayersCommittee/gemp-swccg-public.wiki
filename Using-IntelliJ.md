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