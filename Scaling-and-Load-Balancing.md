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

# Load Balancer with HAProxy SSL Termination

Load Balancer is the sister of cluster so If you make Ant Media Server instances run in Cluster Mode. Then a load balancer will be required to balance the load.

In this documentation, you will learn how to install HAProxy Load Balancer with SSL termination

![](https://raw.githubusercontent.com/mekya/antmedia-doc/master/haproxyssltermination.png)

The configuration below balances RTMP, HLS, HTTP/HTTPS and WebSocket(WS/WSS) connections so that it will be used for RTMP, HLS and WebRTC streaming.

# Installation

## Install HAProxy

You can install HAProxy to both one of the instances that run on Ant Media Server or you can make it run on different instance. For our case, we assume that HAProxy runs on a specific instance. So let's install HAProxy

apt-get install software-properties-common -y
add-apt-repository ppa:vbernat/haproxy-2.0
apt-get update
apt-get install haproxy=2.0.\*

## Install SSL Certificate

If you need to support SSL in load balancer, install the certbot as follows. If you do not plan to support SSL, you can skip this section to Configuration HAProxy

sudo apt-get update
sudo apt-get install software-properties-common
sudo add-apt-repository ppa:certbot/certbot
sudo apt-get update
sudo apt-get install certbot

## Prepare the Certificate

Run the command below to get the certificate, please change example.com with your domain name

sudo certbot certonly --standalone -d example.com -d www.example.com

Combine fullchain.pem and privkey.pem and save it to /etc/haproxy/certs folder

sudo mkdir -p /etc/haproxy/certs
DOMAIN='example.com' sudo -E bash -c 'cat /etc/letsencrypt/live/$DOMAIN/fullchain.pem /etc/letsencrypt/live/$DOMAIN/privkey.pem > /etc/haproxy/certs/$DOMAIN.pem'
sudo chmod -R go-rwx /etc/haproxy/certs

Right now required pem file ready under /etc/haproxy/certs folder to use in HAProxy

## Configuring HAProxy

Move the default configuration file

mv /etc/haproxy/haproxy.cfg{,_backup}

Create and edit new configuration file

nano /etc/haproxy/haproxy.cfg

## Global and Default Parameters

`global`
    `log 127.0.0.1 local0 notice`
    `maxconn 2000`
    `user haproxy`
    `group haproxy`
`defaults`
    `log global`
    `mode http`
    `option forwardfor`
    `option http-server-close`
    `option httplog`
    `option dontlognull`
    `timeout connect 5000`
    `timeout client  5000`
    `timeout server  5000`
    `timeout tunnel  2h  #this is for websocket connections, 2 hours inactivity timeout`
    `timeout client-fin 5000`
    `errorfile 400 /etc/haproxy/errors/400.http`
    `errorfile 403 /etc/haproxy/errors/403.http`
    `errorfile 408 /etc/haproxy/errors/408.http `
    `errorfile 500 /etc/haproxy/errors/500.http`
    `errorfile 502 /etc/haproxy/errors/502.http`
    `errorfile 503 /etc/haproxy/errors/503.http`
    `errorfile 504 /etc/haproxy/errors/504.http`








