`graphql-factory` relies on a `FactoryDefinition` in order to construct types and schemas. The definition closely follows the documented specification with a few additional fields. The following documentation like the official [`GraphQL documentation'](http://graphql.org/docs/api-reference-type-system/), uses [`FlowType`](https://flowtype.org/docs/objects.html#_) to define types

---

**FactoryDefinitionObject**

An object containing all of the definition information that is passed to make for compilation
```
type FactoryDefinitionObject = {
  globals?: ?FactoryGlobalMap
  fields?: ?FactoryFieldBundleMap
  types: FactoryTypeDefinitionMap
  schemas?: FactorySchemaDefinitionMap
}
```

**FactoryGlobalMap**

An optional object containing a map of custom properties that can be used in field resolve functions

```
type FactoryGlobalMap = {
  [key: string]: ?any
}
```

**FactoryFieldBundleMap**

Bundle maps are used to re-use one or more fields in a `GraphQLObjectType` or `GraphQLInputObjectType` using the `extendFields` control property

```
type FactoryFieldBundleMap = {
  [bundleName: string]: FactoryFieldBundle
}

type FactoryFieldBundle = {
  [fieldName: string]: FactoryField
}
```

**FactoryField**

An extended `GraphQL` field type definition