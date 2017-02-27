* [`factory`](./API-Reference#factory)
  * [`.plugin` ( `plugins` ) ](./API-Reference#plugin--plugins-)
  * [`.make` ( `definition`, [`options`] )](./API-Reference#make--definition-)
  * [`.compile` ( `definition` ) ](./API-Reference#compile--definition----as-of-040)
  * [`.registerTypes` ( `typeMap` )](./API-Reference#registertypes--typemap-) - **DEPRECATED as of 0.3.0**
  * [`.utils`](./API-Reference#factoryutils)
    * [`.getTypeConfig` ( `info`, [`path`] )](./API-Reference#gettypeconfig--info-path-)
    * [`.getReturnTypeName` ( `info` )](./API-Reference#getreturntypename--info-)
    * [`.getRootFieldDef` ( `info`, [`path`] )](./API-Reference#getrootfielddef--info-path-)
    * [`.getFieldPath` ( `info`, [`maxDepth=50`] )](./API-Reference#getfieldpath--info-maxdepth50-)
    * [`.toObjectString` ( `object`, [`options`] )](./API-Reference#toobjectstring--object-options---since-v044)
    * [`.Enum` ( `name` )](./API-Reference#enum--name----since-v044)

---
## @factory
### `.plugin` ( `plugins` )
Merges external Factory definitions into the current. Can be called multiple times to add new plugins or with an array of plugins

**Parameters:**
* `plugins` {[`FactoryDefinitionObject`](./Definition#factorydefinitionobject) | [`Array<FactoryDefinitionObject>`](./Definition#factorydefinitionobject) } - One or more definition objects

### `.make` ( `definition`, [`options`] )
Creates types and schemas from a JSON definition and returns a library with types, schemas, and helper functions

**Parameters:**
* `definition` {[`FactoryDefinitionObject`](./Definition#factorydefinitionobject)} - An object containing definition objects
* [`options`] { `Object` } - Options hash *as of 0.4.0*
  * [`compile=true`] - When false, the compile step will not be performed and the types module will handle the expansion of multi-types, extended fields, etc.
  * [`plugin`] { `Array<FactoryDefinitionObject> | FactoryDefinitionObject` } - Factory definition plugins *as of 0.4.1*
  * [`beforeMiddleware`] { `Array<Function> | Function` } - resolve middleware *since 1.2.0*
  * [`afterMiddleware`] { `Array<Function> | Function` } - resolve middleware *since 1.2.0*
  * [`beforeTimeout=5000`] { `Number` } - time in ms before `beforeMiddleware` times out and resolves to an error
  * [`afterTimeout=5000`] { `Number` } - time in ms before `afterMiddleware` times out and resolves to an error

**Returns:**
<br>[`FactoryLib`](./Definition#factorylib) - An object containing GraphQL objects and schema query helper functions

### `.compile` ( `definition` ) - *since 0.4.0*
Expands all multi-types, extended fields, conditional fields, etc into individual definitions and moves objects defined in the schema to their own type objects

**Parameters**
* `definition` {[`FactoryDefinitionObject`](./Definition#factorydefinitionobject)} - An object containing definition objects

**Returns**
<br>[`FactoryDefinitionObject`](./Definition#factorydefinitionobject) - An expanded definition

### `.registerTypes` ( `typeMap` ) - **DEPRECATED as of 0.3.0**
Imports/registers types from external libraries for use in the factory definition. The typeName provided will be used as the [`TypeName`](./Definition#factorymixedtypeconfig) value for the [`FactoryTypeDefinition`](./Definition#factorytypedefinitionmap)

**Parameters:**
* `typeMap` {[`ExternalTypeMap`](./API-Reference#factoryregistertypes--typemap-)} - A mapping of `TypeName` to to `GraphQLObjectType`
```
type ExternalTypeMap = {
  [typeName: string]: GraphQLObjectType
}
```
---
## @factory.utils

### `.getTypeConfig` ( `info`, [`path`] )
Used inside a [`FactoryFieldResolveFn`](./Definition#factoryfieldresolvefn) to get the [`FactoryTypeDefinition`](./Definition#factorytypedefinitionmap) for the current query/mutation

**Parameters:**
* `info` {[`GraphQLResolveInfo`](http://graphql.org/docs/api-reference-type-system/#graphqlobjecttype)} - Resolve info
* [`path`] { [`string`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/string) | [`Array<string>`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/array) } - Path in the `FieldConfig` to get

**Returns:**
<br>[`object`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object) - the `FieldConfig` object itself or the object at the specified path

### `.getReturnTypeName` ( `info` )
Used inside a [`FactoryFieldResolveFn`](./Definition#factoryfieldresolvefn) to get the `TypeName` for the current query/mutation

**Parameters:**
* `info` {[`GraphQLResolveInfo`](http://graphql.org/docs/api-reference-type-system/#graphqlobjecttype)} - Resolve info

**Returns:**
<br>[`string`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/string) - The name of the type

### `.getRootFieldDef` ( `info`, [`path`] )
Used inside a [`FactoryFieldResolveFn`](./Definition#factoryfieldresolvefn) to get factory definition for the root/top level field in a query/mutation

**Parameters:**
* `info` {[`GraphQLResolveInfo`](http://graphql.org/docs/api-reference-type-system/#graphqlobjecttype)} - Resolve info
* [`path`] { [`string`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/string) | [`Array<string>`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/array) } - Path in the field definition to get

**Returns:**
<br>[`object`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object) - The field definition

### `.getFieldPath` ( `info`, [`maxDepth=50`] )
Used inside a [`FactoryFieldResolveFn`](./Definition#factoryfieldresolvefn) to get the field path to the current resolved field

**Parameters:**
* `info` {[`GraphQLResolveInfo`](http://graphql.org/docs/api-reference-type-system/#graphqlobjecttype)} - Resolve info
* [`maxDepth=50`] { [`number`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number) - maximum depth to traverse before returning

**Returns:**
<br>[`Array<string | number>`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/array) - The field path array

### `.toObjectString` ( `object`, [`options`]) - *since v0.4.4*
Used to serialize a JavaScript object into a usable GraphQL string. Enums can be specified by using the string syntax `Enum::<ENUM>` or by using the `factory.utils.Enum(value)` function

**Parameters:**
* `object` {[`object`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)} - Object to serialize
* `options` {[`object`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)} - Options hash
  * `keepNulls=false` {[`boolean`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/boolean)} - keep nulls in the output string when true
  * `noOuterBraces=false` {[`boolean`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/boolean)} - removes outer `{}` or `[]` from the output string when true
  * `safeQuotes=true` **DEPRECATED in 0.4.8** {[`boolean`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/boolean)} - Escapes `"` in strings when `true`

**Returns:**
<br>[`string`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/string) - Serialized object

### `.Enum` ( `name` ) - *since v0.4.4*
Used with the the `toObjectString` method to identify that a value should be treated as an Enum when serialized

**Parameters:**
* `name` {[`string`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/string)} - Enum name

**Returns:**
<br>`EnumType` - Simple object with a `value` field

