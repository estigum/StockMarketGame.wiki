# Introduction
I am using version 3.6 of python.  I was longtime user of 2.7, but decided that it was time to move on to the latest version of python and get of the changes that were not backward compatible.  There are a set of libraries that we need to be able to run this application.  Currently I am running this on both windows and on Linux.  Below are the libraries that are included
* websocket
* websocket-client
* kafka-python
* confluent-kafka
* configparser
* logging
* json
* mysql-connector
* mysql-connector-python
## Installing Libaries
* On Linux
* * pip3 install library_name
* * * Example: pip3 install websocket-client
* On Windows
* * cd C:\Users\<username>\AppData\Local\Programs\Python\Python37
* * python -m pip install library_name
* * * python -m pip install confluent-kafka 
* Also you can go into PyCharm and add it.  Turned out in windows I needed to do this.