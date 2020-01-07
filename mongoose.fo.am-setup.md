sudo apt-get update    
sudo apt-get upgrade    
 
# Install rabbitmq

https://www.rabbitmq.com/install-debian.html#bintray-apt-repo-erlang

echo "deb https://dl.bintray.com/rabbitmq/debian stretch main erlang" | sudo tee /etc/apt/sources.list.d/bintray.rabbitmq.list      
sudo apt-get install apt-transport-https     
sudo apt-get install dirmngr     

apt-key adv --keyserver "hkps.pool.sks-keyservers.net" --recv-keys "0x6B73A36E6026DFCA"
sudo apt-get update    

sudo apt-get install rabbitmq-server

rabbitmq-plugins enable rabbitmq_management

Now visible on `http://mongoose.fo.am:15672/`

Add `/etc/rabbitmq/rabbitmq.conf` file
add `loopback_users.guest = false` to that file

log on with guest/guest

create mongoosedata and mogooseAdmin users with passwords.

# install postgres

https://www.postgresql.org/download/linux/debian/
create `/etc/apt/sources.list.d/pgdg.list` and add
`deb http://apt.postgresql.org/pub/repos/apt/ stretch-pgdg main`

`wget --quiet -O - https://www.postgresql.org/media/keys/ACCC4CF8.asc | sudo apt-key add -`

`sudo apt-get update`
`sudo apt-get install postgresql-9.6`

edit `/etc/postgresql/9.6/main/postgresql.conf`
add `listen_addresses = '*'` to the file

edit `pg_hba.conf` in `/etc/postgresql/9.6/main/pg_hba.conf`
so it has this line
`host all all 0.0.0.0/0 md5`

`sudo service postgresql restart`

`https://www.a2hosting.co.uk/kb/developer-corner/postgresql/managing-postgresql-databases-and-users-from-the-command-line`

createuser --pwprompt --interactive <aidan>

Install postgis
`sudo apt-get install postgresql-9.6-postgis-2.4 postgresql-9.6-postgis-2.4-scripts`

Install the database

dropdb -h mongoose.fo.am -p 5432 -U aidan Foam_auto

createdb -h mongoose.fo.am -p 5432 -U aidan -T template0 Foam_auto

psql -h mongoose.fo.am -p 5432 -U aidan Foam_auto < Foam_auto.sql

# If the database won't drop

https://stackoverflow.com/questions/17449420/postgresql-unable-to-drop-database-because-of-some-auto-connections-to-db

REVOKE CONNECT ON DATABASE 'Foam_auto' FROM public;

Then use:

SELECT pg_terminate_backend(pg_stat_activity.pid)
FROM pg_stat_activity
WHERE pg_stat_activity.datname = 'Foam_auto';

# backup of database

Follow this guide
`https://pranavprakash.net/2017/05/16/automated-postgresql-backups/`
backup location
`/var/backups/postgres`
# install .net

https://www.microsoft.com/net/download/linux-package-manager/debian9/sdk-current

> wget -qO- https://packages.microsoft.com/keys/microsoft.asc | gpg --dearmor > microsoft.asc.gpg
> sudo mv microsoft.asc.gpg /etc/apt/trusted.gpg.d/
> wget -q https://packages.microsoft.com/config/debian/9/prod.list
> sudo mv prod.list /etc/apt/sources.list.d/microsoft-prod.list
> sudo chown root:root /etc/apt/trusted.gpg.d/microsoft.asc.gpg
> sudo chown root:root /etc/apt/sources.list.d/microsoft-prod.list

> sudo apt-get update
> sudo apt-get install dotnet-sdk-2.1

# install my app

`sudo apt-get install git`

`mkdir dotNetThings`
`cd dotNetThings`
`git clone https://github.com/fo-am/MongooseDatabaseDotNet.git`

`cd ~/dotNetThings/MongooseDatabaseDotNet/code/DataReceiver/DataReceiver.Main`

`dotnet restore`
`sudo dotnet publish -c Release --force -o "../deploy"`

setup `appsettings.json` with rabbit username and password, and postgres user and password.

```
{
  "RabbitHostName": "mongoose.fo.am",
  "RabbitUsername": "mongoosedata",
  "RabbitPassword": "pwdForRabbit",
  "PostgresConnection": "Server=mongoose.fo.am;Port=5432;Database=Foam_auto;User Id=MongooseData; Password=PWDforPostgres"
}
```

copy the deploy folder to the bin directory `cp -R deploy /usr/local/bin/DataReceiver`

# install supervisor

`sudo apt-get install supervisor`

make config file in /etc/supervisor/conf.d/DataReceiver.conf

```txt
[program:DataReceiver]
command=dotnet DataReceiver.Main.dll
directory=/usr/local/bin/DataReceiver
autostart=true
autorestart=true
stderr_logfile=/var/log/DataReceiver.err.log
stdout_logfile=/var/log/DataReceiver.out.log
```

supervisorctl reread
supervisorctl update

# Database user set up.
Create Role fullaccess which allows all database functionality then assign a user to that roll to allow people to log on and do stuff in the database.


Create Role MongooseData with secure password.


To give the user permissions
https://dba.stackexchange.com/questions/185782/how-to-allow-user-access-to-non-owned-objects-in-postgres

> `Revoke all on database "Foam_auto" from public`    
> `REVOKE ALL ON SCHEMA mongoose FROM PUBLIC;`    
> `CREATE ROLE fullaccess;`    
> `GRANT fullaccess TO "MongooseData";`    

> `GRANT CONNECT ON DATABASE "Foam_auto" TO fullaccess;`    
> `GRANT USAGE ON SCHEMA mongoose TO fullaccess;`    
> `GRANT SELECT, UPDATE, INSERT, DELETE ON ALL TABLES IN SCHEMA mongoose TO fullaccess;`    
> `GRANT USAGE ON ALL SEQUENCES IN SCHEMA mongoose TO fullaccess;`    

 

# Create a read only roll, and a user to allow reading of data.
Create Role MongooseDataReader
 
To give the user permissions
https://dba.stackexchange.com/questions/185782/how-to-allow-user-access-to-non-owned-objects-in-postgres

> `Revoke all on database "Foam_auto" from public`    
> `REVOKE ALL ON SCHEMA mongoose FROM PUBLIC;`  
> `CREATE ROLE readonlyaccess;`    
> `GRANT readonlyaccess TO "MongooseDataReader";`    

> `GRANT CONNECT ON DATABASE "Foam_auto" TO readonlyaccess;`    
> `GRANT USAGE ON SCHEMA mongoose TO readonlyaccess;`    
> `GRANT SELECT, ON ALL TABLES IN SCHEMA mongoose TO readonlyaccess;`    
> `GRANT USAGE ON ALL SEQUENCES IN SCHEMA mongoose TO readonlyaccess;`    

# Update DataReceiver

`cd ~/dotNetThings/MongooseDatabaseDotNet/`  

`git pull`

`cd ~/dotNetThings/MongooseDatabaseDotNet/code/DataReceiver/DataReceiver.Main`

`rm -r ../deploy`

`dotnet restore`
`sudo dotnet publish -c Release --force -o "../deploy"`

delete `rm ../deploy/appsettings.json` from deploy

backup the appsettings.json file from the current running version.

`cp appsettings.json /home/backups`

supervisorctl stop DataReceiver

`cd /usr/local/bin`
`rm -r /usr/local/bin/DataReceiver`

`cp -R ~/dotNetThings/MongooseDatabaseDotNet/code/DataReceiver/deploy /usr/local/bin/DataReceiver`
`cp /home/backups/appsettings.json /usr/local/bin/DataReceiver/appsettings.json`

supervisorctl start DataReceiver

## on pi

Build DataPipe on pc using buildforlinux.bat
copy folder onto pi
mongoose-2000/dotnet/datapipe

Ensure `appsettings.json` has the correct settings.

# Turn off the system
1st turn off rabbitmq

`service rabbitmq-server stop`

2nd turn off my app 

`supervisorctl stop DataReceiver`

