I am currently planning for the next major release of graphql-factory which will look at the project as a whole and potentially remove core functionality and restructure the api. This page will serve as a place to document the current work.

[`Project`](https://github.com/orgs/graphql-factory/projects/1)

## Features

#### New Features
| Feature | Summary |
| --- | --- |
| Definitions from Objects | Create factory definitions from GraphQL objects |
| Single schema | Create a single schema from multiple schemas, definitions, or types |
| Support Types in definition | Allow GraphQL types in a factory definition |
| Error Middleware | In addition to before and after middleware, add error middleware |
| Result middleware | pass information on the result of a library request to a handler. Use for metrics, etc |

#### Features on the chopping block
| Feature | Justification |
| --- | --- |
| Extendable Fields | It is easy enough to do this in the definition using `Object.assign` and adds too much complexity for the benefit |
| ExternalType imports | The ability to add GraphQL*Type objects to a definition will make this unnecessary |
| Multi-types | Over complicated logic |

## Proposed API

The future API will be chain-able allowing the user to build a configuration via method calls

#### .use(obj, [name])
Registers a plugin, definition, type, function, etc. Optional name for schema objects and functions

### .clone()
Creates a clone of the FactoryChain from the current position

#### .definition
Returns the factory definition

#### .library
Returns a graphql factory library of compiled schemas/helper methods

#### .schemas
Returns a schema hash containing all schemas keyed by name

#### .schema
Returns a single schema from all combined definitions
