In `graphql-js` you are required to create new objects for `GraphQLList` and `GraphQLNonNull` types. Since `graphql-factory` has no new object creation in the definition, field types are defined with a [`FactoryFieldTypeConfig`](https://github.com/bhoriuchi/graphql-factory/wiki/Definition#factoryfieldtypeconfig). 

**Note:** The type string can be any shortened, defined, or registered type name.

### Example

Define a type with different field type requirements

```
let definition = {
  types: {
    Example: {
      value1: 'String'
      value2: ['Int'],
      value3: { type: 'String' },
      value4: { type: ['Int'] },
      value5: { type: 'String', primary: true },
      value6: { type: 'String', nullable: false },
      value7: { type: ['String'], nullable: false },
      value8: { type: 'Float', omitFrom: 'Input' },
      value9: { type: 'ID', omitFrom: [ 'Object', 'Input' ] }
    }
  }
}
```
### Breakdown
* **value1** - A type name, this will be nullable and set the type to `GraphQLString`
* **value2** - A list type of type name, this will set the type to a list of `GraphQLInt` and is equivalent to `new GraphQLList(GraphQLInt)`
* **value3** - Equivalent to example field `value1`
* **value4** - Equivalent to example field `value2`
* **value5** - Sets the type to non-null and is equivalent to `new GraphQLNonNull(GraphQLString)`
* **value6** - Equivalent to example field `value5`
* **value7** - Sets the type to a non-null list and is equivalent to `new GraphQLNonNull(new GraphQLList(GraphQLString))`
* **value8** - Omits the field from a [Multi-Type](https://github.com/bhoriuchi/graphql-factory/wiki/Multi-Types) definition for `Input`
* **value9** - Omits the field from a [Multi-Type](https://github.com/bhoriuchi/graphql-factory/wiki/Multi-Types) definition for types `Object` and `Input`
