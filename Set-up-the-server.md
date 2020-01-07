#### Initial setup and security

Prevent password vulnerabilities by restricting logins to only with ssh key pairs:

- Create users on the server with `adduser username` 
- Add users to sudo: `usermod -aG sudo username`
- Create keys on local machine using `ssh-keygen`
- Copy id_rsa.pub to the user's .ssh directory on the server and rename (or append) it to a file called `authorized_keys`
- Make sure all the ownership of these files is correct (matches the user, not root)

It should be possible for the user to login without a password (other than the one needed locally to unlock their private key). Make sure this works before the next step!!

Remove normal password login from `/etc/ssh/sshd_config` by changing or adding these lines:

    ChallengeResponseAuthentication no
    PasswordAuthentication no
    UsePAM no
    PermitRootLogin no

Run `sudo systemctl reload ssh` and test (on another terminal!) that you can still log in ok. Check that root@... doesn't work too.

#### Install rabbit
update erlang  
https://www.erlang-solutions.com/resources/download.html

Install rabbit  
https://www.digitalocean.com/community/tutorials/how-to-install-and-manage-rabbitmq

`curl http://www.rabbitmq.com/rabbitmq-signing-key-public.asc | sudo apt-key add -`

`sudo apt-get install rabbitmq-server`

##### Install management stuff
https://www.rabbitmq.com/management.html

Create users  
user: mongoosedata  
pwd: See Aidan!

user: mogooseAdmin  
pwd: See Aidan

#### Install dotnet
install git   
`sudo apt-get install git`

Install dotnet  
https://www.microsoft.com/net/download/linux-package-manager/debian9/sdk-2.1.103

do  `git clone https://github.com/fo-am/MongooseDatabaseDotNet.git` in `/usr/local/src/DataReceiver/`

#### build the project for deployment
In folder `/usr/local/src/DataReceiver/MongooseDatabaseDotNet/code/DataReceiver`

`dotnet restore`  
`sudo dotnet publish -c Release --force -o "../deploy"`  

copy the deploy folder to the bin directory
 `cp -R deploy /usr/local/bin/DataReceiver`


#### Install supervisor to monitor the running of the program.
https://www.digitalocean.com/community/tutorials/how-to-install-and-manage-supervisor-on-ubuntu-and-debian-vps

`apt-get install supervisor`

make config file in `/etc/supervisor/conf.d/DataReceiver.conf`

```txt
[program:DataReceiver]
command=dotnet DataReceiver.Main.dll
directory=/usr/local/bin/DataReceiver
autostart=true  
autorestart=true
stderr_logfile=/var/log/DataReceiver.err.log
stdout_logfile=/var/log/DataReceiver.out.log
```

start supervisor
`sudo service supervisor start`    
`sudo supervisorctl reread`  

check server is running  
`sudo supervisorctl`  

I had to `ps -A | grep dotnet` to find a process that was blocking mine and `sudo kill -P <pid>` it.


`tail /var/log/DataReceiver.out.log`  
and  
`tail /var/log/DataReceiver.err.log`  

to see the logs, or look in the `/usr/local/bin/DataReceiver/` for daily logs



#### Backup Database
Follow this guide   
https://pranavprakash.net/2017/05/16/automated-postgresql-backups/

Created file in `/home/aidan/bin/pgbackup.sh`  
`crontab- e`  

```txt
# PostgreSQL Backup
00 00 * * * /home/aidan/bin/pgbackup.sh
```
create `.pgpass` in `/home/aidan` and set `chmod 600 .pgpass`

backup location `/var/backup/postgres/`

