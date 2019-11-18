# DB Based Clustering and Autoscaling

### Enable DB Based Cluster Mode

To run Ant Media Server in DB Based Clustering please follow these steps.

* Install MongoDB into a server. You can look at here.
* Set bind_ip value as 0.0.0.0 in /etc/mongod.conf file to let all connections to the MongoDB.
* Restart Mongodb and make sure that you can connect to the MongoDB with something like sudo systemctl restart mongod

* Make Mongodb start at boot
sudo systemctl enable mongod.service
* Run the command to restart Ant Media Server in DB based cluster mode.
sudo /usr/local/antmedia/change_server_mode.sh cluster <MONGO_SERVER_IP>

Additionally, Do not forget to open 5000 TCP port for all nodes in order to nodes found each other

Note: run the command to exit from cluster mode and restart Ant Media Server in standalone mode.

sudo /usr/local/antmedia/change_server_mode.sh standalone

# Autoscaling

* As new Ant Media Server instances started in DB Based Cluster mode, they are automatically added to the cluster. You can check nodes from Management Console.

http://<ANT_MEDIA_SERVER_NODE_k_IP>:5080/#/cluster

# How DB Based Cluster Works?

* In this mode there are no multicast messages.
* Newly started instance register it to the MongoDB.
* When an instance starts to receive live stream, it register itself as origin of the stream.
* When the load balancer forwards a play request to any of the instances in the cluster, instance get the origin from MondoDB. It fetches live stream from the origin and send to audience.




