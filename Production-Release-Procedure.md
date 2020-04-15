# Accessing the Server

Releasing code on the production GEMP server requires SSH access. Provided you have the server private key file for ec2 (e.g. `gemp-swccg.pem`), you can log in via SSH with the following username/host:

* HostName: `3.12.203.187`
* User: `ec2-user`

**NOTE: IP address has changed recently - check your config file.**

You may want to create a custom config entry in your `~/.ssh/config`. For example, if you have the private key in your `~/.ssh` directory, add the following to that file:
```
Host gemp
    HostName 18.188.192.144
    User ec2-user
    IdentityFile ~/.ssh/gemp-swccg.pem
```

This allows you to log into the production server with the simple command: `ssh gemp`

# Accessing the database

In order to run a GEMP release you must have admin access on the server to enable startup and shutdown modes. You can give any user admin access through the mysql database console by appending an "a" to their `player.type`.

Once logged into the server, you can access the GEMP database with the following command:
```
mysql -u gemp-lotr -p gemp-swccg
```

At the password prompt enter: `gemp-lotr`

(Note: BE VERY CAREFUL. This is the PRODUCTION data and wrong commands could permanently destroy accounts, player's decks, etc)

Use the following command to grant GEMP admin access (updating the USERNAME):
```
UPDATE player SET type = CONCAT('a', type) WHERE name = 'USERNAME';
```

You can exit the mysql console by typing `exit` and hitting enter.

# Updating Images on Production

This is currently a fairly manual process. We are working on making this less painful and error prone.

1. `git pull` on the holotable repo (https://github.com/swccgpc/holotable).
2. In the `Images-HT/starwars/` directory, add/replace the new/changed images in the set paths under the `/large` subpath.
3. On the GEMP production server, update images in the env/images directory with the large images from Holotable, for any new or updated images.

# Performing a GEMP Release

1. Make sure your local code is completely up to date from the upstream `master` branch and you do not have any local changes.
2. Tag the current commit on the `master` branch to mark the code state at release with the date and optional title (Use the format bYYYYMMDD-title): e.g. `git tag -a b20190109-set10-batch01` Add release notes to the description.
3. Push this new tag to the upstream remote (e.g. `git push upstream b20190109-set10-batch01`). Release history is visible in GitHub here: https://github.com/PlayersCommittee/gemp-swccg/releases
4. Build the code. This should create new `web.jar` and `web.zip` files in the `gemp-swccg-async/target/` directory.
5. Put the server in shutdown mode. Visit gemp-swccg/admin.html on the GEMP server when logged in as an admin and click "Shutdown"
6. Identify the running java server process. The following command should give you the process ID (it will be the 2nd column of the first row):
```
ps aux | grep "sudo java"
```
7. **Ensure there are no playing tables. You must kill the server, so any running games will be lost.**
8. Kill the java server process (using the process id from above):
```
sudo kill [process id]
```
9. Transfer these files to the server via [scp](https://en.wikipedia.org/wiki/Secure_copy). (Note, if this release does not contain frontend changes such as new javascript you can skip the web.zip) e.g.
```
scp gemp-swccg-async/target/web.* gemp:~/currentWebJar/
```
**Important**:  Do not transfer these files until the server is shut down! We had a release once where hot-swapping the .jar file actually caused games to die if they used java classes which weren't in-memory.

10. Unzip the frontend assets from the `web.zip` file (if needed):
```
sudo unzip -o currentWebJar/web.zip -d /env/gemp-swccg/web/
```

11. Follow procedure above for "Updating Images on Production"

12. Move to the "currentWebJar" folder
```
cd currentWebJar
```
13. Launch the java server process with the following command (run-gemp.sh does the same thing, so use run-gemp.sh):
```
sudo java -Xmx15g -agentlib:jdwp=transport=dt_socket,server=y,suspend=n,address=5005 -Dlog4j.debug -Dlog4j.configuration=test-log4j.xml -cp web.jar com.gempukku.swccgo.async.SwccgoAsyncServer >>gemp-swccg_output.txt 2>&1 &
```
**Update - we're on a 16GB server for the 2020 MPC so the Xmx is at 15g, set it back to 4g once it's back to normal**
```
14. If everything looks good, put the server in "Startup" mode via the GEMP admin page (gemp-swccg/admin.html) to allow games to be started.

15. Update the ChangeLog on the forums to include all of the changes since the last release. Link is below:
https://www.starwarsccg.org/forums/viewtopic.php?f=964&t=70203&p=1209885#p1209885