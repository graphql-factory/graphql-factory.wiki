* [`factory`](https://github.com/bhoriuchi/graphql-factory/wiki/API-Reference#factory)
  * [`.plugin` ( `plugins` ) ](https://github.com/bhoriuchi/graphql-factory/wiki/API-Reference#plugin--plugins-)
  * [`.make` ( `definition`, [`options`] )](https://github.com/bhoriuchi/graphql-factory/wiki/API-Reference#make--definition-)
  * [`.compile` ( `definition` ) ](https://github.com/bhoriuchi/graphql-factory/wiki/API-Reference#compile--definition----as-of-040)
  * [`.registerTypes` ( `typeMap` )](https://github.com/bhoriuchi/graphql-factory/wiki/API-Reference#registertypes--typemap-) - **DEPRECATED as of 0.3.0**
  * [`.utils`](https://github.com/bhoriuchi/graphql-factory/wiki/API-Reference#factoryutils)
    * [`.getTypeConfig` ( `info`, [`path`] )](https://github.com/bhoriuchi/graphql-factory/wiki/API-Reference#gettypeconfig--info-path-)
    * [`.getReturnTypeName` ( `info` )](https://github.com/bhoriuchi/graphql-factory/wiki/API-Reference#getreturntypename--info-)
    * [`.getRootFieldDef` ( `info`, [`path`] )](https://github.com/bhoriuchi/graphql-factory/wiki/API-Reference#getrootfielddef--info-path-)
    * [`.getFieldPath` ( `info`, [`maxDepth=50`] )](https://github.com/bhoriuchi/graphql-factory/wiki/API-Reference#getfieldpath--info-maxdepth50-)

---
## @factory
### `.plugin` ( `plugins` )
Merges external Factory definitions into the current. Can be called multiple times to add new plugins or with an array of plugins

**Parameters:**
* `plugins` {[`FactoryDefinitionObject`](https://github.com/bhoriuchi/graphql-factory/wiki/Definition#factorydefinitionobject) | [`Array<FactoryDefinitionObject>`](https://github.com/bhoriuchi/graphql-factory/wiki/Definition#factorydefinitionobject) } - One or more definition objects

### `.make` ( `definition`, [`options`] )
Creates types and schemas from a JSON definition and returns a library with types, schemas, and helper functions

**Parameters:**
* `definition` {[`FactoryDefinitionObject`](https://github.com/bhoriuchi/graphql-factory/wiki/Definition#factorydefinitionobject)} - An object containing definition objects
* [`options`] { `Object` } - Options hash *as of 0.4.0*
  * [`compile=true`] - When false, the compile step will not be performed and the types module will handle the expansion of multi-types, extended fields, etc.
  * [`plugin`] { `Array<FactoryDefinitionObject> | FactoryDefinitionObject` } - Factory definition plugins *as of 0.4.1*

**Returns:**
<br>[`FactoryLib`](https://github.com/bhoriuchi/graphql-factory/wiki/Definition#factorylib) - An object containing GraphQL objects and schema query helper functions

### `.compile` ( `definition` ) - *as of 0.4.0*
Expands all multi-types, extended fields, conditional fields, etc into individual definitions and moves objects defined in the schema to their own type objects

**Parameters**
* `definition` {[`FactoryDefinitionObject`](https://github.com/bhoriuchi/graphql-factory/wiki/Definition#factorydefinitionobject)} - An object containing definition objects

**Returns**
<br>[`FactoryDefinitionObject`](https://github.com/bhoriuchi/graphql-factory/wiki/Definition#factorydefinitionobject) - An expanded definition

### `.registerTypes` ( `typeMap` ) - **DEPRECATED as of 0.3.0**
Imports/registers types from external libraries for use in the factory definition. The typeName provided will be used as the [`TypeName`](https://github.com/bhoriuchi/graphql-factory/wiki/Definition#factorymixedtypeconfig) value for the [`FactoryTypeDefinition`](https://github.com/bhoriuchi/graphql-factory/wiki/Definition#factorytypedefinitionmap)

**Parameters:**
* `typeMap` {[`ExternalTypeMap`](https://github.com/bhoriuchi/graphql-factory/wiki/API-Reference#factoryregistertypes--typemap-)} - A mapping of `TypeName` to to `GraphQLObjectType`
```
type ExternalTypeMap = {
  [typeName: string]: GraphQLObjectType
}
```
---
## @factory.utils

### `.getTypeConfig` ( `info`, [`path`] )
Used inside a [`FactoryFieldResolveFn`](https://github.com/bhoriuchi/graphql-factory/wiki/Definition#factoryfieldresolvefn) to get the [`FactoryTypeDefinition`](https://github.com/bhoriuchi/graphql-factory/wiki/Definition#factorytypedefinitionmap) for the current query/mutation

**Parameters:**
* `info` {[`GraphQLResolveInfo`](http://graphql.org/docs/api-reference-type-system/#graphqlobjecttype)} - Resolve info
* [`path`] { [`string`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/string) | [`Array<string>`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/array) } - Path in the `FieldConfig` to get

**Returns:**
<br>[`object`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object) - the `FieldConfig` object itself or the object at the specified path

### `.getReturnTypeName` ( `info` )
Used inside a [`FactoryFieldResolveFn`](https://github.com/bhoriuchi/graphql-factory/wiki/Definition#factoryfieldresolvefn) to get the `TypeName` for the current query/mutation

**Parameters:**
* `info` {[`GraphQLResolveInfo`](http://graphql.org/docs/api-reference-type-system/#graphqlobjecttype)} - Resolve info

**Returns:**
<br>[`string`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/string) - The name of the type

### `.getRootFieldDef` ( `info`, [`path`] )
Used inside a [`FactoryFieldResolveFn`](https://github.com/bhoriuchi/graphql-factory/wiki/Definition#factoryfieldresolvefn) to get factory definition for the root/top level field in a query/mutation

**Parameters:**
* `info` {[`GraphQLResolveInfo`](http://graphql.org/docs/api-reference-type-system/#graphqlobjecttype)} - Resolve info
* [`path`] { [`string`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/string) | [`Array<string>`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/array) } - Path in the field definition to get

**Returns:**
<br>[`object`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object) - The field definition

### `.getFieldPath` ( `info`, [`maxDepth=50`] )
Used inside a [`FactoryFieldResolveFn`](https://github.com/bhoriuchi/graphql-factory/wiki/Definition#factoryfieldresolvefn) to get the field path to the current resolved field

**Parameters:**
* `info` {[`GraphQLResolveInfo`](http://graphql.org/docs/api-reference-type-system/#graphqlobjecttype)} - Resolve info
* [`maxDepth=50`] { [`number`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number) - maximum depth to traverse before returning

**Returns:**
<br>[`Array<string | number>`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/array) - The field path array