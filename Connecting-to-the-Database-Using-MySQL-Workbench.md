Connecting to your local database via MySQL Workbench:

Basically, we just need to tell MySql workbench to SSH into the vagrant virtual machine, and then connect to the DB locally from there.

Steps:
1. Install MySQL Workbench here:  https://www.mysql.com/products/workbench/
2. Add a new database connection:  Database -> Manage Connections -> New
*  Connection Method: Standard TCP/IP over SSH
*  SSH Hostname: 192.168.50.94:22
*  SSH Username: vagrant
*  SSH Password: vagrant
*  MySQL Hostname: 127.0.0.1
*  MySQL Server Port: 3306
*  Username: gemp-lotr
*  Password: gemp-lotr
*  Default Schema: gemp-swccg


After connecting, you should be able to see the database.
