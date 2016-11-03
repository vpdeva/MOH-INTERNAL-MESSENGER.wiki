### Server set up : 
* Install ubutunu server on any of the hosting cloud you have or buy.
 
###  Installing prerequisites
      sudo apt-get install python-software-properties python g++ make

If you are using Ubuntu 12.10, you will need to do the following as well: 

      sudo apt-get install software-properties-common

Add the PPA Repository, which is recommended by Joyent (the maintainers of Node.js):
      
      sudo add-apt-repository ppa:chris-lea/node.js

Update the package list: 
      sudo apt-get update

Install Node.js: 
      sudo apt-get install nodejs

Installing Sails.js: 
      sudo npm install sails –g

Upload sails folder at /var/www/%your project name%
Upload socket folder at /var/www/%socketfoldername%

**To install socket.io follow below steps**

Set up Express.io 
      npm install -g express 

This will install the Express command line tool, which will aid in creating a basic web application. Once you have Express installed, follow these steps to create an empty Express project:

      mkdir socketio-test

      cd socketio-test

      express

      npm install

These commands will create an empty Express project in the directory we just created socketio-test. We then run npm install to get all the dependencies that are needed to run the app. To test the empty application, run node app then navigate your browser to http://yourDropletIp-or-domainName:3000. You should get a simple welcome message saying: "Welcome to Express".

To install Socket server and Sailjs thread running in background we use PM2 server by typing below command
      sudo npm install pm2 -g
Then start both the procress using pm2 

Type cd “/var/www/%your project name% “ 
Type pm2 app.js

Again type “at /var/www/%socketfoldername%”
Type pm2 app.js
A very easy mongo Database installation : 
      type sudo nano “mongo_install.bash“

Copy paste below lines 

apt-key adv --keyserver keyserver.ubuntu.com --recv 7F0CEB10
echo "deb http://downloads-distro.mongodb.org/repo/ubuntu-upstart dist 10gen" | tee -a /etc/apt/sources.list.d/10gen.list
apt-get -y update
apt-get -y install mongodb-10gen

Type  : sudo bash ./mongo_install.bash

If everything is successful, you should see the output contain a PID of the newly started MongoDB process:
mongodb start/running, process 2368

That’s it . 
-----------------------------------------------------------------------------------------------------------

### Changes required in Ionic Project 

Open www->Js->Socket.io->Services->socket.js. Type your ip address in this file append with port 3000 and then run the Ionic app on iOS or android and start chatting.

_**ENJOY CHATTING!!**_