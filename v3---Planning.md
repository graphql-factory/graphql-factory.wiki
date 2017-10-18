I am currently planning for the next major release of graphql-factory which will look at the project as a whole and potentially remove core functionality and restructure the api. This page will serve as a place to document the current work.

[`Project`](https://github.com/orgs/graphql-factory/projects/1)

#### New Features
| Feature | Summary |
| --- | --- |
| Definitions from Objects | Create factory definitions from GraphQL objects |
| Single schema | Create a single schema from multiple schemas, definitions, or types |
| Support Types in definition | Allow GraphQL types in a factory definition |

#### Features on the chopping block
| Feature | Justification |
| --- | --- |
| Extendable Fields | It is easy enough to do this in the definition using `Object.assign` and adds too much complexity for the benefit |
| ExternalType imports | The ability to add GraphQL*Type objects to a definition will make this unnecessary |