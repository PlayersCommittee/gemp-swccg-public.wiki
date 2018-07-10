IntelliJ is an IDE for Java development. You can import the `gemp-swccg` project, and it will help with code completion, compiling, etc.

## Importing the project

---todo---

## Setup IntelliJ to build artifacts (web.jar & web.zip):

With the `gemp-swccg` project open in IntelliJ:

1. View -> Tool Windows -> Maven Projects
2. Click arrow to expand `gemp-swccg` -> `Lifecycle`
3. Right click `install` and select `Execute After Build`

Now when you build the project, it will create the `web.jar` and `web.zip` artifacts in the `gemp-swccg-async/target/` directory. These can be run directly with the `./run-gemp.sh` command in the dev virtual machine.
