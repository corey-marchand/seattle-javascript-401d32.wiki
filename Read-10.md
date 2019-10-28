**GraphQL is declarative: **

* Query responses are decided by the client rather than the server. A GraphQL query returns exactly what a client asks for and no more.


**GraphQL is compositional: **

* A GraphQL query itself is a hierarchical set of fields. The query is shaped just like the data it returns. It is a natural way for product engineers to describe data requirements.
* GraphQL is strongly-typed: A GraphQL query can be ensured to be valid within a GraphQL type system at development time allowing the server to make guarantees about the response. This makes it easier to build high-quality client tools


**How does GraphQL operate?**

* Query: Queries are a read-only operation, used by the client to request data from the server.
* Mutation: Mutations are used to write new data, update existing data, or delete data.
* Subscription: A GraphQL client can subscribe to an event on the server, and when the event occurs, the server 
  notifies the client on an already-established channel between client and server.

**Components of GraphQL**

* Client: A network client requests data using the GraphQL language. The GraphQL specification allows clients to 
  send a query to request data.
* Server: The server is the component that parses incoming GraphQL queries, then resolves and executes the query 
  to send a response back to the client. The query parser, validator, and resolvers are core GraphQL server 
  components.
* Parser: The parser tokenizes each query according to specification, and converts the query into a representation 
  that the machine can understand. The parser is responsible for checking the syntax of the incoming string.
* Schema Validation: After syntactical analysis of the GraphQL query by the parser, the server performs semantic 
  checks by verifying and validating the query against the schema definition (a schema defines the structure of 
  objects and the relationship between them). This allows queries to jump to different points in the graph and 
  navigate.
* GraphQL also offers other schema advantages: with GraphQL, the API schema and the database schemas are 
  decoupled, which offers the flexibility of connecting API schema with many backends while hiding complex 
  database schema from API users.
* Resolver: A RESTful API can have multiple endpoints, but with GraphQL, there’s a single, multifunction URL that 
  can interpret, parse, process, execute query payload, and send the requested data back to the client. That means 
  there is a need for an intelligence layer between various client data sources since the server receives client 
  requests and has to fetch the necessary data according to the client’s instructions. This intelligence layer is 
  created by using resolver functions. Clients can write code in resolver functions to get data from a backend 
  database. This allows the GraphQL server to respond to different data sources from a single point of entry.

