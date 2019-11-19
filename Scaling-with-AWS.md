In this blog post, we’re going to tell how to setup a Scalable Ant Media Server Cluster in Amazon Web Services. This solution that really cut the costs for projects that need scalable ultra low latency streaming. Let me explain how. Assume that your project needs scalable ultra low latency streaming. There are a few options to start.

* Implement your own ultra low latency solution.
* Use one of the [ Platform as a Service (PaaS)](https://en.wikipedia.org/wiki/Platform_as_a_service) solutions.
* Use a scalable software solution that you can run on your own cloud. You’ll just use your own [https://en.wikipedia.org/wiki/Infrastructure_as_a_service](Infrastructure as a Service (IaaS)) to create your streaming service.

Actually first option is something like inventing the wheel again. It likely takes long time according to your expertise.  Second option is ok if you have good amount of budget. The third option seems best in terms of low cost and full control. It just requires some experience in cloud.

## Infrastructure as a Service is already rising

When you have your own scalable ultra low latency streaming service, then you can take advantage of several things. For instance, you likely have an agreement with your Infrastructure as a Service (IaaS) provider(AWS, Azure,…) about some discounts. So that you can use these discounts for your streaming service as well.  Another option is that you will have the full control to scaling your streamers and viewers. In other words, Infrastructure as a Service is already rising. Let it rise for you.

Let’s get started how to start your own scalable ultra low latency streaming service on AWS.

![](https://raw.githubusercontent.com/mekya/antmedia-doc/master/N-Origin-N-Edge-Cluster-1.png)

Let me give some brief definitions.

* **Load Balancer:**  LB is the entrance point for the publishers and players. Load Balancer accepts the requests from publishers or players and forwards the requests to the available node in the cluster.
* **Origin Auto-Scalable Group:** Nodes(Instances) in the origin group accepts the publish requests and ingest the incoming WebRTC stream. When an origin instance accepts a WebRTC stream, it saves the related information to the MongoDB Database Server.
There may be one node or multiple node in origin group. It may even be manually or auto scalable. In our deployment, it’s auto-scalable in AWS.
* **Edge Auto-Scalable Group:** Node(Instances) in the edge group accepts the play requests. Then it learns from MongoDB which origin node has the related stream. After that it gets the stream from related origin node and sends the stream to the player.
* **MongoDB Database Server:** Ant Media Server uses MongoDB in clustering. Streams information are saved to MongoDB so that edge instances can learn any stream’s origin node.

Right now let’s start with installing MongoDB Server

## Step 1: Install MongoDB Server

The procedure below shows how to start an instance in AWS EC2 service as well. In other words, if you have no experience about AWS, you can even install MongoDB Server as follows. If you know how to start an instance in AWS, just skip to “Install MongoDB to Your Instance”

* [Signup](https://aws.amazon.com/) to AWS if you don’t have an account yet.  Login to AWS Management Console. Then click EC2 Service as shown in the image below.
