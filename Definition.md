`graphql-factory` relies on a `FactoryDefinition` in order to construct types and schemas. The definition closely follows the documented specification with a few additional fields. The following documentation like the official [`GraphQL documentation'](http://graphql.org/docs/api-reference-type-system/), uses [`FlowType`](https://flowtype.org/docs/objects.html#_) to define types

**FactoryDefinitionObject**
An object containing all of the definition information that is passed to make for compilation
```
type FactoryDefinitionObject = {
  globals?: ?object
  fields?: ?FactoryFieldBundleMap
  types: FactoryTypeDefinitionMap
  schemas?: FactorySchemaDefinitionMap
}
```