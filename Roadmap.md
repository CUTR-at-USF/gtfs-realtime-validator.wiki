# Milestone 1.0 - Initial Release

What needs to be done 
* Change the database structure to support storing errors according to the GTFS-RT and GTFS feed. (Under Progress)
* Finalize interface for displaying detailed error information 
* Add pagination for feeds checked
* Numbering scheme for errors and warnings
* Unit tests for the Rules identified

Once the above is completed, a mechanism to gather rules for the validator will be discussed in the mailing lists 

# Milestone 2.0
* Use an ORM tool(Hibernate) for managing the database connectivity
While the initial setup was manageable with a direct calls from the JDBC, the validator has grown in complexity which makes it difficult to maintain. In the next major version, Hibernate should be incorporated in order to make thinks easier to maintain.

# Milestone 3.0
* Change the web client to use an Single Page Application architecture 
Using a SPA framework such as Angular would make the application better organized and easier to understand