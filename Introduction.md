# Introduction

##### Why?
You may be asking *"Why should I use `graphql-factory` in my project? The `graphql-js` library itself is not difficult to use once you grasp the basic concepts"*. Though this is true, I found myself writing a lot of redundant code for similar models in one of my projects and decided that it would be great if I could define all of my types and schemas in JSON without having to worry about instantiating new GraphQL objects in the process.

The goal of this project became

* Leverage the same definition structure as the `graphql-js` library without the need for directly creating new objects with the addition of a few control/configuration fields
* Provide a simple and understandable syntax for defining `GraphQLList` and `GrapQLNonNull` types
* Within a type or schema definition, reference other types by their name instead of the object
* Create partial definitions that can be reused throughout the entire project
* Provide a user defined data store that can be referenced by field resolve functions
* Override field definitions at the object level
