## Component of a Neo4j Graph

The Neo4j components that are used to define the graph data model are:

* Nodes
* Labels
* Relationships
* Properties

#### Domain Understanding


* Identify the stakeholders and developers of the application.

* With the stakeholders and developers:
    * Describe the application in detail.
    * Identify the users of the application (people, systems).
    * Agree upon the use cases for the application.
    * Rank the importance of the use cases.


### Data Modeling Process:

1. Understand the domain and define specific use cases (questions) for the application.
2. Develop the initial graph data model:
    * Model the nodes (entities).
    * Model the relationships between nodes.
3. Test the use cases against the initial data model.
4. Create the graph (instance model) with test data using Cypher.
5. Test the use cases, including performance against the graph.
6. Refactor (improve) the graph data model due to a change in the key use cases or for performance reasons.
7. Implement the refactoring on the graph and retest using Cypher.


