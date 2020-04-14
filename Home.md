Welcome to the gemp-swccg development!

* [[Development Workflow]]
* [[Using IntelliJ]]
* [[Card template/checklist]]
* [[Testing a PR locally]]
* [[Using the IntelliJ Debugger]]
* [[Dev Tips and Tricks]]
* [[Configuring a new Virtual Set in Gemp codebase]]
* [Production Release Process](https://github.com/PlayersCommittee/gemp-swccg/wiki/Production-Release-Procedure)
* [Creating A New Set In GEMP](https://github.com/PlayersCommittee/gemp-swccg/wiki/Creating-a-New-Set-in-GEMP)
* [[Common Coding Mistakes and Gotchas]]
* [GIT Cheatsheet](https://github.com/PlayersCommittee/gemp-swccg/wiki/GIT-Cheatsheet)
* [[Connecting to the Database Using MySQL Workbench]] (https://github.com/PlayersCommittee/gemp-swccg/wiki/Connecting-to-the-Database-Using-MySQL-Workbench)

SSL Cert renewal:<br />
-Log into the production server via SSH<br />
-run this<br />
service nginx stop<br />
certbot-auto renew<br />
service nginx start