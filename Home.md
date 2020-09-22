# React Admin and Loopback 4 Crud Sample
 
## getting started

This is a sample with a React Admin and Loopback4 to implement Crud operations on `products` and `users` by requesting  APIs with LoopBack4 Provider that you can install with `npm install react-admin-loopback4-adapted`.

## installation 

### install node v12.18.3 with nvm 
follow the instructions to get node in your local machine
`sudo apt install curl`,
`curl https://raw.githubusercontent.com/creationix/nvm/master/install.sh | bash`,
`source ~/.profile ` ,
`nvm install v12.18.3`,
`nvm use v12.18.3`

### install npm
 install the node package manager `npm`  with the command `sudo apt install npm`

### install the packages

After cloning the project with `git clone https://github.com/PlanetConectus/LoopBack4ReactAdminExample.git` get inside the `ecommerce` folder in both `Frontreactadmin` and `BackendLoopbackV4` folders and install the node packages with the commande `npm install`.

### Setting up mongoDb 
install mongoDb from the official website `https://docs.mongodb.com/manual/tutorial/install-mongodb-on-ubuntu/` and follow the guide to get the final release `MongoDB 4.4`

**note** : _if an error occur when you try to open the mongodb console with the command `mongo` check if the `mongod.service` is in active state with the command `sudo systemctl status mongod.service`_ , you can activate the `mongod.service` with the command `sudo systemctl start mongod.service`,
if you want to activate `mongod.service` automatically on startup of ubuntu use the following comands:
`sudo systemctl enable mongod.service` then `sudo systemctl start mongod.service`.


### Setting up mongodb Complass
install mongodb Compass from the official website `https://www.mongodb.com/try/download/compass` and follow instructions to get it on your local machine.this tool helps you to manage easily your database. 

### 






