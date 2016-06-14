Some objects may be very similar in definition but different in type. If only a few properties are different, it would be more efficient to be able to create a single definition that is able to produce more than one type. This is what using `Multi-Types` provides.

* [Create](https://github.com/bhoriuchi/graphql-factory/wiki/Multi-Types#create)
* [Name](https://github.com/bhoriuchi/graphql-factory/wiki/Multi-Types#name)
* [Exclude Fields](https://github.com/bhoriuchi/graphql-factory/wiki/Multi-Types#excluding-fields)

##### Create
To create a multi-type definition you need to provide more than one type in a type definition's [`FactoryMixedTypeConfig`](https://github.com/bhoriuchi/graphql-factory/wiki/Definition#factorymixedtypeconfig).
```
User: {
  type: [ 'Object', Input ],
  ...
}
```
##### Name
If no names are provided in the [`FactoryMixedTypeConfig`](https://github.com/bhoriuchi/graphql-factory/wiki/Definition#factorymixedtypeconfig), the name value + the shortened type name will be used (e.g. `UserInput`) for all types except "Object" which will use the name value (e.g. `User`).

The following are all equivalent and produce a types `User` and `UserInput`
```
User: {
  type: [ 'Object', 'Input' ]
}
User: {
  type: [ 'Object', { Input: 'UserInput' } ]
}
User: {
  type: [ { Object: 'User' }, { Input: 'UserInput' } ]
}
User: {
  type: { Object: 'User', Input: 'UserInput' },
}
User: {
  type: { Object: null, Input: null }
}
```
The following are also equivalent and produce the types `CustomUser` and `SimpleUserIn`
```
User: {
  type: [ { Object: 'CustomUser' }, { Input: 'SimpleUserIn' } ]
}
User: {
  type: { Object: 'CustomUser', Input: 'SimpleUserIn' },
}
```

##### Excluding Fields

In order to exclude certain fields from specific types, the `omitFrom` property can be added to the [`FactoryFieldTypeConfig`](https://github.com/bhoriuchi/graphql-factory/wiki/Definition#factoryfieldtypeconfig) with a value of [`FactoryTypeEnum`](https://github.com/bhoriuchi/graphql-factory/wiki/Definition#factorytypeenum) or an Array of [`FactoryTypeEnum`](https://github.com/bhoriuchi/graphql-factory/wiki/Definition#factorytypeenum) for each type that the field should be omitted from.

The following examples of `User` are equivalent and will result in the `User` type having fields `id` and `name` while the `UserInput` type will only have the field `name`
```
User: {
  type: [ 'Object', 'Input' ],
  fields: {
    id: { type: 'String', omitFrom: 'Input' },
    name: 'String'
  }
}

User: {
  type: [ 'Object', 'Input' ],
  fields: {
    id: { type: 'String', omitFrom: [ 'Input' ] },
    name: 'String'
  }
}
```
