# Introduction
This application uses Kafka for all the messaging.  We are going to create a bunch of topics that we both publish on and listen on.  The individual components are the ones that create topics by publishing on them and other subscribe to them.
## Starting ZooKeeper
* Winodws
* * Bring up console window 
* * Type zkserver
* Linux
* * Bring up console window
* * Type bash /opt/zookeeper-3.4.14/bin/zkServer.sh start-foreground  - make sure su hadoop first.
## Starting Kafka
* Windows
* * Bring up console window
* * cd main kafka directory.  One below bin.
* * Type .\bin\windows\kafka-server-start.bat .\config\server.properties  - This will start up the server
* Linux
* * Bring up console window
* * cd /opt/kafka
* * sudo /opt/kafka/bin/kafka-server-start.sh /opt/kafka/config/server.properties   - This will start up the server.
## Deleting Topics
There will be reasons to cleanup the data.  Some sites will tell you to run a kafka command to delete topics. Don't do this.  Do it through a ZooKeeper utility.  Follow the following steps.
* Bring up console window
* cd ZooKeeper bin directory
* Type the following commmand.   .\zkCli.cmd
* Type the following to see all current topics. ls /brokers/topics  - This will display a list of topics.
* Type the following for each topic. rmr /brokers/topics/<TOPIC>.  Replace <TOPIC> with the actual name of topic.  Feel free to run the ls /brokers/topics to see it gone.
* Once done type quit
* Now we need to delete the kafka data files. go to main Kafka directory.  Look for a directory with kafka and ends with -logs.  Delete that.
* Then go under the logs directory and just delete all the files.
## Setting retention with Kafka
* You don't want to keep records forever.  You can set how long to retain them.  This is also important for recovery.  You don't want to run the app for a year to get all messages.
* Command: ./kafka-configs.sh --zookeeper localhost:2181 --entity-type topics --alter --entity-name GDAXFeed --add-config retention.ms=60000
* * This will alter topic GDAXFeed.  If aother topic just replace that.  This will keep data for 60 seconds.

## Useful links
* Kafka information for Python - https://pypi.org/project/kafka-python/
* Setting up Kafka on Linux - https://hevodata.com/blog/how-to-install-kafka-on-ubuntu/
* Setting up Zookeeper on Linux - https://linuxconfig.org/how-to-install-and-configure-zookeeper-in-ubuntu-18-04
