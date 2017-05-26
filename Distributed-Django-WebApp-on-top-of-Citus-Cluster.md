# Distributed Django WebApp on top of Citus Cluster

_In this post thoughts will be shared on how to approach an able to scale solution while designing and implementing a Django application._
 
## Why to go distributed
Ok well it's a trend! Doing a quick search through the internet, one can find many advantages of distibuted databases, such as sharding, multiple points of failure, high availability, horizontal scaling etc.

However there is something that may not have crossed our minds when we design and start implementing our application. Let's say that now you are not sure if you need any kind of data distribution, so you don't even consider about designing a distributed solution or even you think about it you quickly abandon that thought cause you don't know if it would be really valuable for the future.

In fact this may be proved to be your bigest nightmare in the future were you will actually need to distribute your system/DB. Consider the data migrations, the redesign decisions that you will have to tackle.  
> So why not to just design in scale even though you don't want to implement in scale yet? 
Having designed your app with a potential of distributing is a great thought and decision you should take.

## How to design with distributed potentials
In order to design your Django App, with a distributed potential you need to isolate the application implementation from the DB system. In this way you will have an application ready to run on top of a single instance DB or on clustered DB.
Awesome?

## How to achieve this?
In order to have our Django application run on top of single or clustered DB we need the appropriate software to handle our DB. In this approach we choose [CitusData](/www.citusdata.com).

## CitusData
Citus Data scales out PostgreSQL, taking relational power further for real-time applications. The CitusDB database offers a unique combination of massive parallelism, real-time reads/writes, and rich PostgreSQL expressiveness including native support for JSON data.

## Combining CitusData with our Django Application
Given the fact that our Django Application will run with Postgres as a backend DB engine, we will try to achieve having a Citus Cluster under our Django Application instead of having a simple Postgres engine.

And it's quite simple! We just point our Django application to talk to the master node of the Citus Cluster we have already set up.
After that, having the Citus Cluster up and running you have a fully functional Django Application that configured to run with Postgres but actually having a whole cluster (big or single instance) handling its data.

Consequently the Application will be agnostic of the DB layer. Even if you run a single instance Citus Cluster or million-instance cluster, your application will not know it and it's not something the application should care about. 

## The result
With the described approach you split the layers, and you can implement your application without caring if it could scale in the future, cause scaling is something the DB layer will handle. And having a top-tier software handling this stuff is a great advantage. Note that Citus is provides all the basic functionality for the free versions, and if in the future you need more you can just upgrade. Even if you never need to distribute your data, you will just have single instance cluster just like having a simple Postgres enigine. So why not to provide the potential to your application to go distributed, and decide later if you actually needed? 

## Demo
If you are interested in how you can implement this approach you can find a [demo](https://github.com/ChrsMark/django_citus/), where you will find a Dockerized Django App design to run on top of Citus, as well as all the stuff needed to configure in order run the distributed app and experiment with it.
Enjoy! 