In this blog post, we’re going to tell how to setup a Scalable Ant Media Server Cluster in Amazon Web Services. This solution that really cut the costs for projects that need scalable ultra low latency streaming. Let me explain how. Assume that your project needs scalable ultra low latency streaming. There are a few options to start.

* Implement your own ultra low latency solution.
* Use one of the [ Platform as a Service (PaaS)](https://en.wikipedia.org/wiki/Platform_as_a_service) solutions.
* Use a scalable software solution that you can run on your own cloud. You’ll just use your own [Infrastructure as a Service (IaaS)](https://en.wikipedia.org/wiki/Infrastructure_as_a_service) to create your streaming service.

Actually first option is something like inventing the wheel again. It likely takes long time according to your expertise.  Second option is ok if you have good amount of budget. The third option seems best in terms of low cost and full control. It just requires some experience in cloud.

## Infrastructure as a Service is already rising

When you have your own scalable ultra low latency streaming service, then you can take advantage of several things. For instance, you likely have an agreement with your Infrastructure as a Service (IaaS) provider(AWS, Azure,…) about some discounts. So that you can use these discounts for your streaming service as well.  Another option is that you will have the full control to scaling your streamers and viewers. In other words, Infrastructure as a Service is already rising. Let it rise for you.

Let’s get started how to start your own scalable ultra low latency streaming service on AWS.

![](https://raw.githubusercontent.com/mekya/antmedia-doc//master/images/N-Origin-N-Edge-Cluster-1.png)

Let me give some brief definitions.

* **Load Balancer:**  LB is the entrance point for the publishers and players. Load Balancer accepts the requests from publishers or players and forwards the requests to the available node in the cluster.
* **Origin Auto-Scalable Group:** Nodes(Instances) in the origin group accepts the publish requests and ingest the incoming WebRTC stream. When an origin instance accepts a WebRTC stream, it saves the related information to the MongoDB Database Server.
There may be one node or multiple node in origin group. It may even be manually or auto scalable. In our deployment, it’s auto-scalable in AWS.
* **Edge Auto-Scalable Group:** Node(Instances) in the edge group accepts the play requests. Then it learns from MongoDB which origin node has the related stream. After that it gets the stream from related origin node and sends the stream to the player.
* **MongoDB Database Server:** Ant Media Server uses MongoDB in clustering. Streams information are saved to MongoDB so that edge instances can learn any stream’s origin node.

Right now let’s start with installing MongoDB Server

## Step 1: Install MongoDB Server

The procedure below shows how to start an instance in AWS EC2 service as well. In other words, if you have no experience about AWS, you can even install MongoDB Server as follows. If you know how to start an instance in AWS, just skip to “Install MongoDB to Your Instance”

* [Signup](https://aws.amazon.com/) to AWS if you don’t have an account yet.  Login to [AWS Management Console](https://console.aws.amazon.com/). Then click EC2 Service as shown in the image below.

![](https://raw.githubusercontent.com/mekya/antmedia-doc/master/images/aws1.png)

* Click “Launch” Instance.

![](https://raw.githubusercontent.com/mekya/antmedia-doc/master/images/aws2.png)

* Search for “Ubuntu” and Select “Ubuntu 16.04”.

![](https://raw.githubusercontent.com/mekya/antmedia-doc/master/images/aws3.png)

* Choose Instance Type like m4.xlarge or m5.xlarge series. There are two points here.
  * First one is you may optionally choose a bigger instance according to your streaming load.
  * Second one don’t use any m5a instances because they have ARM architecture.

Then click “Review and Launch”.

![](https://raw.githubusercontent.com/mekya/antmedia-doc/master/images/aws4.png)

* Click “Edit Security Groups” in the image.

![](https://raw.githubusercontent.com/mekya/antmedia-doc/master/images/aws5.png)

* Add “22” and “27017” TCP ports as follows in the image. Warning is critical for security. We’ll restrict source into a VPC later. Just click “Review and Launch” .

![](https://raw.githubusercontent.com/mekya/antmedia-doc/master/images/aws6.png)

* In the coming window, Click “Launch” button again. Then it will ask to specify key file. Choose “Create new key pair” and click “Download Key Pair” button. After key file is downloaded. Click “Launch Instances”

![](https://raw.githubusercontent.com/mekya/antmedia-doc/master/images/aws7.png)

* Right now, your instances should be launching as shown in the image

![](https://raw.githubusercontent.com/mekya/antmedia-doc/master/images/aws8.png)

* Go to EC2 Instances and Click “Connect” button.

![](https://raw.githubusercontent.com/mekya/antmedia-doc/master/images/aws9.png)

* It shows a dialog as follow and connect to instance via ssh

![](https://raw.githubusercontent.com/mekya/antmedia-doc/master/images/aws10.png)

* Right now, you should connect to your instance. To Connect your instance, open a terminal and run a command something like. Please change {YOUR_KEY_FILE} and {INSTANCE_PUBLIC_IP} with your own credentials. For our case, they are “ant.pem” and “ec2-35-159-50-16.eu-central-1.compute.amazonaws.com”

> ssh -i {YOUR_KEY_FILE} ubuntu@{INSTANCE_PUBLIC_IP}

## Install MongoDB to Your Instance

* After you get connected, run the following commands in order to install MongoDB to your instance
```
$ sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv 9DA31620334BD75D9DCB49F368818C72E52529D4
$ echo "deb [ arch=amd64,arm64 ] https://repo.mongodb.org/apt/ubuntu xenial/mongodb-org/4.0 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-4.0.list
$ sudo apt-get update
$ sudo apt-get install -y mongodb-org
```
* Open /etc/mongod.conf file with an editor like nano and change bind_ip value to 0.0.0.0  to let MongoDB accept connections in all interfaces and save it.

`sudo nano /etc/mongod.conf`

![](https://raw.githubusercontent.com/mekya/antmedia-doc/master/images/mongodb.png)

Press “Ctrl + X” to save the file.

Restart mongod and enable service.
```
sudo systemctl restart mongod
sudo systemctl enable mongod.service
```
MongoDB installation is complete, just save your MongoDB instance’s local address somewhere. We will use it in later.

## Step 2: Install Scalable Origin Group

* Click “Auto Scaling > Launch Configurations” and Click “Create Launch Configurations”

![](https://raw.githubusercontent.com/mekya/antmedia-doc/master/images/aws11.png)

* Click “AWS Marketplace” on the left side menu. Search for “Ant Media Server” and Choose the “Ant Media Server Enterprise” and Click “Select”

![](https://raw.githubusercontent.com/mekya/antmedia-doc/master/images/aws12.png)











