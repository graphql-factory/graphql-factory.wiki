`graphql-factory` relies on a `FactoryDefinitionObject` in order to construct types and schemas. The definition closely follows the documented specification with a few additional fields. The following documentation like the official [`GraphQL documentation`](http://graphql.org/docs/api-reference-type-system/), uses [`FlowType`](https://flowtype.org/docs/objects.html#_) to define types

---
##### FactoryDefinitionObject

An object containing all of the definition information that is passed to make for compilation
```js
type FactoryDefinitionObject = {
  globals?: ?FactoryGlobalMap;
  fields?: ?FactoryFieldBundleMap;
  externalTypes?: ?FactoryExternalTypeMap; 
  types: FactoryTypeDefinitionMap;
  schemas?: FactorySchemaDefinitionMap;
  functions?: FactoryFunctionMap;
}
```
---
##### FactoryLib

Object returned from `Factory.make()` containing the compiled types and schemas along with the original definition
```js
type FactoryLib = {
  _definitions: FactoryLibDefinitions,
  [schemaName: string]: FactorySchemaQueryFn
}

type FactoryLibDefinitions = {
  globals: FactoryGlobalMap,
  utils: FactoryUtilsMap,
  definition: FactoryDefinitionWithoutGlobalsObject // globals removed
}

type FactoryUtilsMap = {
  [utilName: string]: FactoryUtil // See API documentation for Factory.Utils
}

type FactorySchemaQueryFn = {
  query: string<GraphQLQuery>,
  rootValue?: ?any,
  contextValue?: ?any,
  variableValues?: ?{[key: string]: any},
  operationName?: ?string
}
```
---
##### FactoryExternalTypeMap

Mapping of `GraphQLObjectType` objects
```js
type FactoryExternalTypeMap = {
  [typeName: string]: GraphQLObjectType
}
```
---
##### FactoryFunctionMap

Mapping of `Function` objects
```js
type FactoryFunctionMap = {
  [functionName: FactoryFunctionName]: Function
}

type FactoryFunctionName = string;
```
---
##### FactoryGlobalMap

An optional object containing a map of custom properties that can be used in field resolve functions. It is essentially a JavaScript object
```js
type FactoryGlobalMap = {
  [key: string]: ?any;
}
```
---
##### FactoryFieldBundleMap

Bundle maps are used to re-use one or more fields in a `GraphQLObjectType` or `GraphQLInputObjectType` using the `extendFields` control property
```js
type FactoryFieldBundleMap = {
  [bundleName: string]: FactoryFieldConfigMap;
}
```
**Example**
```js
{
  Entity: {
    id: { type: 'String', nullable: false },
    name: 'String'
  }
}
```
---
##### FactoryFieldConfigMap

An augmented `GraphQL` field config type definition
```js
type FactoryFieldConfigMap = {
  [fieldName: string]: FactoryFieldConfig |
    FactoryConditionalFieldConfigMap;
}

type FactoryFieldConfig = {
  type: FactoryTypeDefinitionMap;
  args?: FactoryArgumentConfigMap;
  resolve?: FactoryFieldResolveFn | FactoryFunctionName;
  deprecationReason?: string;
  description?: ?string;
}

type FactoryConditionalFieldConfigMap = {
  [type: FactoryTypeEnum]: FactoryFieldConfig
}
```
---
##### FactoryFieldResolveFn

The `FactoryFieldResolveFn` is a `GraphQLFieldResolveFn` that has had the `FactoryLibDefinitions` object bound to the `this` parameter. This allows you to access the compiled `FactoryLibDefinitions` properties inside the resolve which is useful for building resolve functions that handle multiple types/use-cases
```js
type FactoryFieldResolveFn = (
  source?: any,
  args?: {[argName: string]: any},
  context?: any,
  info?: GraphQLResolveInfo
) => any
```
---
##### FactoryTypeDefinitionMap

Determines types and options for a field. Allows multi-type functionality
```js
type FactoryTypeDefinitionMap = {
  [typeName: string]: FactoryTypeDefinition;
}

type FactoryTypeDefinition = FactoryGQLScalarType |
  FactoryGQLObjectType |
  FactoryGQLInputObjectType | 
  FactoryGQLInterfaceType |
  FactoryGQLUnionType |
  FactoryGQLEnumType;
```
---
##### FactoryExtendFieldsConfig

Allows the re-use of `FactoryFieldBundleMap` objects with optional overrides to `FactoryFieldConfig` properties
```js
type FactoryExtendFieldsConfig = string<BundleName> |
  FactoryExtendedFieldsBundleMap

type FactoryExtendedFieldsBundleMap = {
  [bundleName: string]: FactoryFieldMergeMap
}

type FactoryFieldMergeMap = {
  [fieldName: string]: FactoryFieldConfigOverrideMap |
    Array<FactoryFieldConfigOverrideMap>
}

type FactoryFieldConfigOverrideMap = {
  [propName: string]: any
}
```
---
##### FactoryGQLScalarType

Modified `GraphQLScalarType`
```js
type FactoryGQLScalarType = {
  type: "Scalar";
  name?: string;
  description?: ?string;
  serialize: (value: mixed) => ?InternalType | FactoryFunctionName;
  parseValue?: (value: mixed) => ?InternalType | FactoryFunctionName;
  parseLiteral?: (valueAST: Value) => ?InternalType | FactoryFunctionName;
}
```
---
##### FactoryGQLObjectType

Modified `GraphQLObjectType`
```js
type FactoryGQLObjectType = {
  type?: "Object";
  extendFields?: FactoryExtendFieldsConfig;
  name?: string;
  interfaces?: FactoryInterfaceConfig;
  fields: FactoryFieldConfigMap;
  isTypeOf?: (value: any, info?: GraphQLResolveInfo) => boolean |
    FactoryFunctionName;
  description?: ?string
}
```
---
##### FactoryGQLInterfaceType

Modified `GraphQLInterfaceType`
```js
type FactoryGQLInterfaceType = {
  type: "Interface";
  extendFields?: FactoryExtendFieldsConfig;
  name?: string
  fields: FactoryFieldConfigMap;
  resolveType?: (value: any, info?: GraphQLResolveInfo) => ?GraphQLObjectType |
    FactoryFunctionName,
  description?: ?string
}
```
---
##### FactoryGQLUnionType

Modified `GraphQLUnionType`
```js
type FactoryGQLUnionType = {
  type: "Union";
  name?: string,
  types: Array<TypeName>,
  resolveType?: (value: any, info?: GraphQLResolveInfo) => ?GraphQLObjectType |
    FactoryFunctionName,
  description?: ?string
}
```
---
##### FactoryGQLEnumType

Modified `GraphQLEnumType`
```js
type FactoryGQLEnumType = {
  type: "Enum";
  name?: string;
  values: FactoryEnumValuesMap;
  description?: ?string;
}

type FactoryEnumValuesMap = FactoryEnumValueConfigMap |
  GraphQLEnumValueConfigMap;

type FactoryEnumValueConfigMap = {
  [enumName: string]: any
}
```
---
##### FactoryGQLInputObjectType

Modified `GraphQLInputObjectType`
```js
type FactoryGQLInputObjectType = {
  type: "Input";
  extendFields?: FactoryExtendFieldsConfig;
  name?: string
  fields: FactoryFieldConfigMap;
  description?: ?string;
}
```
---
##### FactoryTypeEnum

Shortened identifiers for core GraphQL types
```js
type FactoryTypeEnum = "Object" |
  "Enum" | 
  "Input" |
  "Scalar" | 
  "Interface" | 
  "Union";
```

##### FactoryPrimitiveTypeEnum

Shortened identifiers for core GraphQL primitive types
```js
type FactoryPrimitiveTypeEnum = "String" | 
  "Int" | 
  "Boolean" | 
  "Float" | 
  "ID";
```
---

##### FactoryMultiTypeMap

A mapping of object types to their names. Missing, undefined, null, or empty string ('') values default to the `typeKey` for "Object" and the `typeKey` + `FactoryTypeEnum` for all other types
```js
type FactoryMultiTypeMap = {
  [type: FactoryTypeEnum]: ?string;
}
```
---

##### FactoryMixedMultiType

A mixed type
```js
type FactoryMixedMultiType = FactoryTypeEnum | FactoryMultiTypeMap;
```
---

##### FactoryArgumentConfigMap

Argument map
```js
type FactoryArgumentConfigMap = {
  [argName: string]: FactoryArgumentConfig;
}

type FactoryArgumentConfig = {
  type: FactoryMixedTypeConfig;
  defaultValue?: any;
  description?: ?string;
}
```
---

##### FactoryMixedTypeConfig

```js
type FactoryMixedTypeConfig = FactorySimpleTypeConfig |
                                   FactoryFieldTypeConfig |
                                   FactoryConditionalTypeConfigMap;

type TypeName = string;

type FactorySimpleTypeConfig = TypeName |
                               Array<TypeName> |
                               GraphQLObject |
                               Array<GraphQLObject>;

type FactoryConditionalTypeConfigMap = {
  [typeName: FactoryTypeName]: FactorySimpleTypeConfig |
                               FactoryFieldTypeConfig;
}
```
---
##### FactoryFieldTypeConfig

Field configuration that allows you to specify list, non-null, and multi-type options
```js
type FactoryFieldTypeConfig = {
  type: FactorySimpleTypeConfig;
  primary?: Boolean;
  nullable?: Boolean;
  omitFrom? : FactoryTypeEnum | Array<FactoryTypeEnum>;
}
```
---
##### FactorySchemaDefinitionMap

Contains all schema definitions

```js
type FactorySchemaDefinitionMap = {
  [schemaName: string]: FactorySchemaDefinition;
}

type FactorySchemaDefinition = {
  query: TypeName |
    FactoryFieldTypeConfig |
    FactoryGQLObjectType;
  mutation?: TypeName |
    FactoryFieldTypeConfig |
    FactoryGQLObjectType;
  subscription?: TypeName |
    FactoryFieldTypeConfig |
    FactoryGQLObjectType;
}
```
