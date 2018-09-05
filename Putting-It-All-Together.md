The database needs to generate the db-routing.yml file located in the /app/config/ directory. This can be performed by running the shell script generaterouting.sh
eg:
```
sh generaterouting.sh
```
This will iterate through the following directories:
src/components
src/extensions
lib/Gossamer/Core/Components

It will read all the bootstrap.yml files and generate the db-routing.yml based on the various patterns it indexes from the bootstrap files.