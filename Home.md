Welcome to the topic_store wiki!

# Using convert.py to extract rosbags


## From the LAR database

setup some environment variables first we use in the examples:

```bash

# some environment variables, you need a valid user that has read permission on the database
MONGOUSER=reader
MONGOPASS=getyoursecretpasswordandputithere

# selecting the database
MONGODB=ff_rasberry

# selecting the collection to go through
COLLECTION=2021_riseholme_framos_cameras

```

Now some examples 

## extract ROS bag of a session

Here, for a query on a specific session:

```bash
# doing the export with a specific query (-q). Here we chose a dedicated recording session. 
# Note that the server requires SSL/TLS connection. We accept an insecure certificate here.

rosrun topic_store convert.py -i "mongodb://$MONGOUSER:$MONGOPASS@files.lar.lincoln.ac.uk:8098/?authSource=$MONGODB&tls=true&tlsInsecure=true" \
    -c$COLLECTION -q '{"_ts_meta.session":"ObjectId(616800e44e5e826889b3f5dd)"}' \
    -o session_616800e44e5e826889b3f5dd.bag
```

One can also add a _projection_ (`-p`), i.e., select which fields should be extracted, here only the laser data:
```bash
rosrun topic_store convert.py -i "mongodb://$MONGOUSER:$MONGOPASS@files.lar.lincoln.ac.uk:8098/?authSource=$MONGODB&tls=true&tlsInsecure=true" \
    -c$COLLECTION -q '{"_ts_meta.session":"ObjectId(616800e44e5e826889b3f5dd)"}' \
    -p '{"robot.laser": 1}' \
    -o session_616800e44e5e826889b3f5dd.bag
```



# interact with the mongodb server using mongoshell

Get all the distinct session IDs (can be useful to make the query above

```bash
echo "db.getCollection('$COLLECTION').distinct('_ts_meta.session')"| mongo --ssl --sslAllowInvalidCertificates "mongodb://$MONGOUSER:$MONGOPASS@files.lar.lincoln.ac.uk:8098/$MONGODB?authSource=$MONGODB"
```

Simiarly, we could get all nodes the robot has ever been at:

```bash
echo "db.getCollection('$COLLECTION').distinct('robot.current_node.data')"| mongo --ssl --sslAllowInvalidCertificates "mongodb://$MONGOUSER:$MONGOPASS@files.lar.lincoln.ac.uk:8098/$MONGODB?authSource=$MONGODB"
```
