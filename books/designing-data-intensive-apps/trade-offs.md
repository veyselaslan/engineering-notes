# Trade-Offs in Data Systems Architecture

An application is data-intensive if *the data management* is one of the primary challenges in developing the application. **Storing and processing large data volumes, managing changes to data, ensuring consistency in the face of failures and concurrency**.

An application is compute-intensive if the challenge is *parallelizing a very large computation*.

## Operational vs Analytical Systems
- Operational systems consist of the backend services and data infrastructure where data is created- for example, by serving external users. Here, the application code both reads and modifies the data in its databases, based on the actions performed by the users. 
- Analytical systems serve the needs of business analysts and data scientists. They contain a read-only copy of the data from the operational systems, and they are optimized for the types of data processing that are needed for analytics.

### Characterizing Transaction Processing and Analytics
- OLTP - Online Transaction Processing: An operational system typically looks up a small number of records by a key (a point query). Records are inserted, updated, or deleted based on the user's input. These applications are interactive (that's why it is called online)
- OLAP - Online Analytical Processing: Analytical query scans over a huge number of records and calculates aggregate statistics rather than returning the individual records to the user. 

### Systems of Record and Derived Data
- Systems of record: also known as a source of truth, holds authoritative or canonical version of data. When new data comes in- for example, as user input-- it is first written here. 
- Derived data systems: Data in a derived system is the result of taking existing data from another system and transforming or processing it in some way. If you lose derived data, you can re-create it from the original source.

## Distributed vs Single Node Systems
A system that involves several machines communicating via a network is called a **distributed system**. Each of the processes participating in a distributed system is called **a node.** 
You might want to use this type of system for various reasons
1. **Inherent distribution**: If an application involves two or more interacting users, each using their own device, the communication between the devices will have to occur via a network.
2. **Requests between cloud services**: If data is stored in one service but processed in another, that data must be transferred over the network from one service to the other. Cloud native systems and microservices are therefore distributed.
3. **Fault tolerance/high availability**: If your app needs to continue working even if one machine (or several machines, or the network, or the entire datacenter) goes down, you can use multiple machines to give you redundancy. When one fails, another one can take over.
4. **Scalability**: If your data volume or computing requirements grow bigger than a single machine can handle, you can potentially spread the load across multiple machines.
5. **Latency**: If you have users around the world, you might want to have servers in various regions worldwide so that each user can be served from a server that is geographically close to them. That avoids the users having to wait for network packets to travel halfway around the world to answer their requests.
6. **Elasticity**: If you app is busy at some times and idle at others, a cloud deployment can scale up or down to meet the demand so that you pay only for resources you are actively using. 
7. **Specialized hardware**: Different parts of the system can take advantage of different types of hardware to match their workload. An object store may use machines with many disks but few CPUs, whereas a data analysis system may use machines with lots of CPU and memory.
8. **Legal compliance**: Some countries have data residency laws that require data about people in their jurisdiction to be stored and processed geographically within that country. A country law might enforce companies to store financial data/invoices in their own country.
9. **Sustainability**: If you have flexibility on where and when to run your jobs, you might be able to run them at a time and in a place where plenty of renewable electricity is available and avoid running them when the power grid is under strain. This can reduce carbon emissions.
> These reasons apply to both services that you write yourself (application code) and services consisting of off-the-self software (such as databases)

 ### Problems with Distributed Systems
 - Every request and API call that traverses the network needs to deal with the possibility of failure.
 - Making a call to another service is still vastly slower than calling a function in the same process. Rather than transferring the data from storage to a separate machine that processes it, it can be faster to bring the computation to the machines that already has the data. More nodes are not always faster; in some cases, a simple single-threaded program can perform significantly better than a cluster over 100 CPU cores.
 - Troubleshooting a distributed system is often difficult, if the system is slow to respond, how do you figure out where the problem lies? Collecting data about execution of a system and allowing data to be queried in ways that allow both high-level metrics and individual events to be analyzed. Tracing tools suc as OpenTelemetry, Zipkin, and Jaeger allows you to track client called which server for which operation and how long each call took.
 - When each service has its own database, maintaining consistency of data across those services becomes the application's problem. Distributed transactions are a possible technique for ensuring consistency, but they are rarely used in a micservices context because they run counter to the goal of making services independent from each other, and many databases don't support them.
 - For all these reasons, performing a task on a single machine is often much simpler and cheaper than setting up a distributed system. 

### Microservices and Serverless
The most common way of distributing a system across multiple machines is to divide them into clients and servers and let the clients make requests to the servers. Most commonly, HTTP is used for this communication.

This way of building applications has traditionally been called a **service oriented architecture (SOA)**; more recently, the idea has been refined into a **microservices architecture**. *In a microservices architecture, a service has one well-defined purpose, each service exposes an API that can be called by clients via the network, and each service has one team that is responsible for its maintenance*. Cloud native systems make heavy use of decomposition into services, but on-premises systems can use a service-oriented approach too.

**Advantages of microservices**
- It can be updated independently
- Reducing coordination effort among teams
- Can be assigned the hardware resources it needs  
- Hiding the implementation details behind an API means the service owners are free to change the implementation without affecting clients.
- It is common for each service to have its own database and not to share databases between services. Sharing a database would effectively make the entire database structure a part of the service's API, and then that structure would be difficult to change. Also one service's queries to negatively impact the performance of other services.
**Disadvantages of microservices**
- Increase complexity, testing during development can be complicated, since you need to run all the other services it depends on.
- Challanging to evolve. Clients that call an API expect it to have certain fields. Changing these types of fields can cause clients to fail.
> Microservices are primarily a technical solution to a people problem: allowing different teams to make progress independently without having to coordinate with each other. This is valuable in a large company but in a small company with fewer teams, it is likely to be unnecessary overhead.

### Serverless, or function as a service
The cloud provider automatically allocates and frees hardware resources as needed, based on the incoming requests to your service, the server less approach is bringing metered billing to code execution, you pay only for the time that your app code is running.
Many infra providers impose a time limit on function execution and limit runtime environments, and services might suffer from slow start times when a function is first invoked. Each server less function execution still runs on a server, but subsequent executions might run on a different one.
