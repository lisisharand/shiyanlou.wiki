# Steps to connect to database
## install pymongo
sudo pip3 install pymongo
## start Mongodb server
sudo service mongod start
## import data into Mongodb
mongoimport --db shiyanlou --collection contests --file ~/contests.json --jsonArray

## Example
python3 getrank.py 1
