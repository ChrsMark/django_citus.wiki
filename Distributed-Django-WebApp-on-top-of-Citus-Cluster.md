

#  Distributed Django WebApp on top of Citus Cluster

## In this post it thoughts will be shared on how to approach an able to scale solution while designing and implementing a Django application.
 
## Why to go distributed
Ok well it's a trend! Doing a quick search through the internet, one can find many advantages of distibuted databases, such as sharding, multiple points of failure, high availability horizontal scaling etc.

However there is something that may not have crossed our minds when we design and start implementing our application. Let's tell that now, you are not sure if you need any kind of data distribution so you don't even consider about designing a distributed solution or even you think about it you quickly abandon that thought cause you don't know if it would be really valuable in the feature.

This may be a nightmare in the feature were you will actually need to distribute your system/DB. Consider the data migrations, the redesign decisions that you will have to tackle.  
So why not to just design in scale even though you don't want to implement in scale yet? 
Having designed your app with a potential of distributing is a great thought and decision you should take.

## How to design with distributed potentials
In order to design your Django App, with a distributed potential you need to isolate the application implementation from the DB system. In this way you will have an application ready to run on top of a single instance DB or on clustered DB.
Awesome?

## How to achieve this?
In order to have our Django application run on top of single or clustered DB we need the appropriate software to handle our DB. In this approach we choose [CitusData](/www.citusdata.com).

## CitusData
Citus Data scales out PostgreSQL, taking relational power further for real-time applications. The CitusDB database offers a unique combination of massive parallelism, real-time reads/writes, and rich PostgreSQL expressiveness including native support for JSON data.