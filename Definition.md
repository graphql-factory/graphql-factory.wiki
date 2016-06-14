`graphql-factory` relies on a `FactoryDefinitionObject` in order to construct types and schemas. The definition closely follows the documented specification with a few additional fields. The following documentation like the official [`GraphQL documentation`](http://graphql.org/docs/api-reference-type-system/), uses [`FlowType`](https://flowtype.org/docs/objects.html#_) to define types

---
**FactoryDefinitionObject**

An object containing all of the definition information that is passed to make for compilation
```
type FactoryDefinitionObject = {
  globals?: ?FactoryGlobalMap,
  fields?: ?FactoryFieldBundleMap,
  types: FactoryTypeDefinitionMap,
  schemas?: FactorySchemaDefinitionMap
}
```
---
**FactoryGlobalMap**

An optional object containing a map of custom properties that can be used in field resolve functions. It is essentially a JavaScript object
```
type FactoryGlobalMap = {
  [key: string]: ?any
}
```
---
**FactoryFieldBundleMap**

Bundle maps are used to re-use one or more fields in a `GraphQLObjectType` or `GraphQLInputObjectType` using the `extendFields` control property
```
type FactoryFieldBundleMap = {
  [bundleName: string]: FactoryFieldBundle
}

type FactoryFieldBundle = {
  [fieldName: string]: FactoryFieldConfig
}
```
**Example**
```
{
  Entity: {
    id: { type: 'String', nullable: false },
    name: 'String'
  }
}
```
---
**FactoryFieldConfig**

An augmented `GraphQL` field config type definition
```
type FactoryFieldConfig = {
  type: FactoryTypeDefinitionMap,
  args?: FactoryArgumentConfigMap,
  resolve?: GraphQLFieldResolveFn,
  deprecationReason?: string,
  description?: ?string,
}
```
---

**FactoryTypeDefinitionMap**

Determines types and options for a field. Allows multi-type functionality. The `FactoryTypeDefinition` below only documents the additional fields added to a GraphQL object definition of types `GraphQLScalarType`, `GraphQLObjectType`, `GraphQLInputObjectType`, `GraphQLInterfaceType`, `GraphQLUnionType`, and `GraphQLEnumType`. The standard fields are notated by `...`
```
type FactoryTypeDefinitionMap = {
  [typeName: string]: FactoryTypeDefinition
}

type FactoryTypeDefinition = {
  type?: FactoryTypeEnum | 
    FactoryMultiTypeMap | 
    Array<FactoryMixedMultiType>,
  extendFields?: FactoryExtendFieldsConfig
  ...
}
```
---

**FactoryTypeEnum**

Shortened identifiers for core GraphQL types
```
type FactoryTypeEnum = "Object" | "Enum" | "Input" | "Scalar" | "Interface" | "Union"
```

**FactoryPrimitiveTypeEnum**

Shortened identifiers for core GraphQL primitive types
```
type FactoryPrimitiveTypeEnum = 'String' | 'Int' | 'Boolean' | 'Float' | 'ID'
```
---

**FactoryMultiTypeMap**

A mapping of object types to their names. Missing, undefined, null, or empty string ('') values default to the `typeKey` for "Object" and the `typeKey` + `FactoryTypeEnum` for all other types
```
type FactoryMultiTypeMap = {
  [type: FactoryTypeEnum]: ?string
}
```
---

**FactoryMixedMultiType**

A mixed type
```
type FactoryMixedMultiType = FactoryTypeEnum | FactoryMultiTypeMap
```
---

**FactoryArgumentConfigMap**

Argument map
```
type FactoryArgumentConfigMap = {
  [argName: string]: FactoryArgumentConfig
}

type FactoryArgumentConfig = {
  type: FactoryMixedTypeConfig,
  defaultValue?: any,
  description?: ?string,
}
```
---

**FactoryMixedTypeConfig**

```
type FactoryMixedTypeConfig = FactorySimpleTypeConfig |
                                   FactoryTypeConfig |
                                   FactoryConditionalTypeConfigMap

type FactorySimpleTypeConfig = string |
                               Array<string> |
                               GraphQLObject |
                               Array<GraphQLObject>

type FactoryConditionalTypeConfigMap = {
  [typeName: FactoryTypeName]: FactorySimpleTypeConfig |
                               FactoryTypeConfig
}

type FactoryTypeConfig = {
  type: FactorySimpleTypeConfig,
  primary?: Boolean,
  nullable?: Boolean,
  omitFrom? : string | Array<string>
}
```
---