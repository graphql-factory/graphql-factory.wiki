# #Introduction

You may be asking *"Why should I use `graphql-factory` in my project? The `graphql-js` library itself is not difficult to use once you grasp the basic concepts"*. Though this is true, I found myself writing a lot of redundant code for similar models in one of my projects and decided that it would be great if I could define all of my types and schemas in JSON without having to worry about instantiating new GraphQL objects in the process.

The goal of this project became

* Leverage the same definition structure as the `graphql-js` library without the need for directly creating new objects with the addition of a few control/configuration fields
* Provide a simple and understandable syntax for defining `GraphQLList` and `GrapQLNonNull` types
* Within a type or schema definition, reference other types by their name instead of the object
* Create multiple types with similar fields from the same definition
* Create partial definitions that can be reused throughout the entire project
* Provide a user defined data store that can be referenced by field resolve functions
* Override field definitions at the object definition level
* Import and use types from other libraries
* Provide a single object that contains all of the object types along with helper methods for executing GraphQL queries

By creating a library with these requirements, this
```
const UserGroup = new GraphQLObjectType({
  name: 'UserGroup',
  fields: {
    id: { type: new GraphQLNonNull(GraphQLString) },
    name: { type: new GraphQLNonNull(GraphQLString) },
    email: { type: GraphQLString }
  }
})

const UserGroupInput = new GraphQLInputObjectType({
  name: 'UserGroupInput',
  fields: {
    name: { type: new GraphQLNonNull(GraphQLString) },
    email: { type: GraphQLString }
  }
})

const User = new GraphQLObjectType({
  name: 'User',
  fields: {
    id: { type: new GraphQLNonNull(GraphQLString) },
    name: { type: new GraphQLNonNull(GraphQLString) },
    email: { type: GraphQLString },
    groups: { type: new GraphQLList(UserGroup) }
  }
})

const UserInput = new GraphQLInputObjectType({
  name: 'UserInput',
  fields: {
    name: { type: new GraphQLNonNull(GraphQLString) },
    email: { type: GraphQLString },
    groups: { type: new GraphQLList(GraphQLString) }
  }
})

const UserSchema = new GraphQLSchema({
  query: new GraphQLObjectType({
    name: 'UserQuery',
    fields: {
      users: {
        type: new GraphQLList(User),
        resolve: function () {
          // get all users
        }
      }
    }
  }),
  mutation: new GraphQLObjectType({
    name: 'UserMutation',
    fields: {
      create: {
        type: User,
        args: {
          name: { type: new GraphQLNonNull(GraphQLString) },
          email: { type: GraphQLString },
          groups: { type: new GraphQLList(GraphQLString) }
        },
        resolve: function () {
          // create a user
        }
      }
    }
  })
})

```
Becomes
```
import * as graphql from 'graphql'
import GraphQLFactory from 'graphql-factory'

let factory = GraphQLFactory(graphql)

let definition = {
  fields: {
    Entity: {
      id: { type: 'String', nullable: false, omitFrom: ['Input'] },
      name: { type: 'String', nullable: false },
      email: 'String'
    }
  },
  types: {
    User: {
      type: [ 'Object', 'Input' ],
      extendFields: 'Entity',
      fields: { groups: ['UserGroup'] }
    },
    UserGroup: {
      type: [ 'Object', 'Input' ],
      extendFields: 'Entity'
    }
  },
  schemas: {
    UserSchema: {
      query: {
        fields: {
          users: {
            type: ['User'],
            resolve: function () {
              // get all users
            }
          }
        }
      },
      mutation: {
        fields: {
          create: {
            type: 'User',
            args: {
              name: { type: 'String', nullable: false },
              email: { type: 'String' },
              groups: { type: ['String'] }
            },
            resolve: function () {
              // create a user
            }
          }
        }
      }
    }
  }
}

let lib = factory.make(definition)
```
The code is similar, but you will notice a few things about the `graphql-factory` code
* Everything is defined in a single JavaScript object
* There are no new GraphQL objects being explicitly created
* One type definition is used to create 2 type objects
* Fields that share the same properties are reusable
* Types are referenced by their names
* The making a `GraphQLList` of a specific type requires that the name of the object be the only item in an array
* `GraphQLNonNull` is identified by adding a `nullable: false` to the type config field