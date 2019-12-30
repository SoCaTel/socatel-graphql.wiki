Welcome to the SoCaTel GraphQL API wiki!

# Quick introduction
The SoCaTel project has received funding from the European Union’s Horizon 2020 Research and Innovation Programme under the Grant Agreement Nº 769975. More details at [https://www.socatel.eu/](https://www.socatel.eu/).

A Knowledge Base has been constructed with mechanisms to extract data from online data sources, run a semantic annotation on them and make the resulting linked data available for consumption, all that automatically.

The Data Acquisition Layer consists of multiple handlers that consume data from the following online data sources: 

1.	Social Media 
    a.	Twitter
    b.	Facebook
2.	Open Data 
    a.	Statistical and Research Data 
    b.	Governmental Data 
3.	Linked Open Data 

The semantic pre-processing layer mapS the structure of the raw datasets with the SoCaTel conceptual data model. Data is converted in Resource Description Framework (RDF) via an Extraction, Transformation, Load (ETL) and storage process within the GraphDB triplestore.

This GraphQL API allows software modules to interface the SoCaTel semantic repository (GraphDB triplestore), abstracting the complexity of the underlying SPARQL query language native. GraphQL does not talk directly to GraphDB, so-called resolvers are used to convert all GraphQL queries into SPARQL queries.

# Queries definition
Development in GraphQL is schema-first. A schema defines what queries can be performed against a GraphQL server, what each query takes as input, and what each query returns as output. The schema does not explain how the server fetches the result; it describes what the result should look like.

graphql-java library offers two different ways of defining the schema: 
Programmatically as Java code 
Special graphql dsl file (called SDL).

We have chosen the second way, because it allows to define the GraphQL schema in a language-agnostic way and it’s also the notation used in the GraphQL specification.

A basic schema using the SDL:

`type Post {`
    `identifier: ID!`
    `description: String!`
    `language: String!`
    `numLikes: Int!`
    `numReplies: Int!`
`}`


GraphQL provides a small set of predefined scalar types: Boolean, ID, Int, Float, and String. But we can define our own custom scalar types as well.

We have defined a custom type representing dates and times.

Here’s how we can declare and use a custom scalar type called DateTime instead just a simple string:
scalar DateTime

`type Post {`
   `…`
   `creationDate: DateTime!`
`}`

Defining a custom scalar type in the schema is not enough. We also need to tell the GraphQL engine how to convert values of that type from the internal representation used in our code when writing a response or reading a request.

`@Component`
`public class GraphQLProvider {`
   `....`
   `private RuntimeWiring buildWiring() {`
       `return RuntimeWiring.newRuntimeWiring()`
               `.type(newTypeWiring("Query")`
                       `.dataFetcher("postById", postDataFetchers.getPostByIdDataFetcher())`
                       `.dataFetcher("posts", postDataFetchers.getPostsDataFetcher())`
                       `.dataFetcher("searchByTopics", genericDataFetchers.searchByTopicsDataFetcher()))`
               `.scalar(ExtendedScalars.Date)`
               `.scalar(ExtendedScalars.DateTime)`
               `.build();`
   `}`
   `....`
`}`

Queries are used by the client to request the data it needs from the server. Unlike REST APIs where there’s a clearly defined structure of information returned from each endpoint, GraphQL always exposes only one endpoint, allowing the client to decide what data it really needs from a predefined pattern. Here’s an example:

`{`
    `posts {`
        `identifier`
        `description`
    `}`
`}`

The post field in our query above is called the root field of the query. Anything that comes after the root field is known as the payload.
Since we only added identifier and description in the payload, the query will return a list of all the post like this:

`{`
   `"data": {`
       `"posts": [`
           `{`
               `"identifier": "1101908829393113088"`
           `},`
           `{`
               `"identifier": "1101908835365736449"`
           `},`
           `{`
               `"identifier": "1101289820066848768"`
           `},`
        `…`
      `]`
    `}`
`}`


This capability is described by GraphQL as ask just for what you need and you’ll get exactly that.
This way we have more flexibility over the data we receive from the server, which is immensely valuable for many reasons.
Also we can defined an argument in our schema for getting a single post from its id or topic, we can pass in the id as an argument, like this:

`{`
    `postById(identifier: "1101908829393113088") {`
   	 `identifier`
   	 `description`
    `}`
`}`

As expected, this query returns the post whose id matches our argument:

`{`
   `"data": {`
       `"postById": {`
           `"identifier": "1101908829393113088",`
           `"description": "Have you visited my website? Check out my content at https://t.co/0qcS7oH4bY #blog #blogging #blogger #website #writing #writer #author #books #bookworm #reader https://t.co/JGjQACE6j7"`
       `}`
   `}`
`}`

 


