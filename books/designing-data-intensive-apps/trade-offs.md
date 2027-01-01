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
