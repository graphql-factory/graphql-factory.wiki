* [`factory.make` ( `definition` )](https://github.com/bhoriuchi/graphql-factory/wiki/API-Reference#factorymake--definition-)

---
### Factory
#### `Factory.make` ( `definition` )
Creates types and schemas from a JSON definition and returns a library with types, schemas, and helper functions

**Parameters:**
<br>`definition` {[`FactoryDefinitionObject`](https://github.com/bhoriuchi/graphql-factory/wiki/Definition#factorydefinitionobject)}
<br>An object containing the `globals`, `fields`, `types`, and `schemas`

**Returns:**
<br>[`FactoryLib`](https://github.com/bhoriuchi/graphql-factory/wiki/Definition#factorylib)
<br>An object containing GraphQL objects and schema query helper functions

#### `Factory.registerTypes` ( `typeMap` )
Imports/registers types from external libraries for use in the factory definition. The typeName provided will be used as the [`TypeName`](https://github.com/bhoriuchi/graphql-factory/wiki/Definition#factorymixedtypeconfig) value for the [`FactoryTypeDefinition`](https://github.com/bhoriuchi/graphql-factory/wiki/Definition#factorytypedefinitionmap)

**Parameters:**
<br>`typeMap` {[`ExternalTypeMap`]()}
<br>A mapping of `TypeName` to to `GraphQLObjectType`
```
type ExternalTypeMap = {
  [typeName: string]: GraphQLObjectType
}
```
