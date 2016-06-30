/usr/local/Cellar/mongodb/3.2.6


install mongodb:
1. brew install mongodb

//this command show you a path where mongodb has installed . keep it safe. it is needed later

 now create a datbase directory by command below: 
 2. mkdir -p /data/db
 3. sudo chown omarfaroque /data/db

 Set up the path to start mongodb from anywhere: 
 4. nano .bash_profile

 edit bash file: 
 5.
 export MONGO_PATH=(path you saved paste it here)
 export PATH=$PATH:$MONGO_PATH/bin

 //now save it
 6. mongod


 If it says, mongodb is running and permission defined, do the steps below: 
  brew services restart mongodb
  brew services stop mongodb


  Now give the command mogod

  WOW it works like charm....


To start mongodb server:
 brew services start mongodb 

