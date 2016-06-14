Some objects may be very similar in definition but different in type. If only a few properties are different, it would be more efficient to be able to create a single definition that is able to produce more than one type. This is what using `Multi-Types` provides. In practice, `Object` and `Input` are the most efficient multi-types

* [Create](https://github.com/bhoriuchi/graphql-factory/wiki/Multi-Types#create)
* [Name](https://github.com/bhoriuchi/graphql-factory/wiki/Multi-Types#name)
* [Exclude Fields](https://github.com/bhoriuchi/graphql-factory/wiki/Multi-Types#excluding-fields)
* [Conditional Field Types](https://github.com/bhoriuchi/graphql-factory/wiki/Multi-Types#conditional-field-types)
* [Example](https://github.com/bhoriuchi/graphql-factory/wiki/Multi-Types#example)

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

##### Conditional Field Types

When creating multi-types, the type of a field may be different for each of the multi-types. 

An example of this is when creating an `Object`/`Input` multi type that requires a field be a string when the type is an `Input` and a defined type when it is an `Object`

To achieve this, a [`FactoryConditionalTypeConfigMap`](https://github.com/bhoriuchi/graphql-factory/wiki/Definition#factorymixedtypeconfig) can be used
```
Location: {...}

User: {
  type: [ 'Object', 'Input' ],
  fields: {
    id: 'String',
    location: {
      Object: 'Location',
      Input: { type: 'String', nullable: false }
    }
  }
}
```

### Example

Pulling all of the previous concepts

```
let definition = {
  types: {
    User: {
      type: [ 'Object', 'Input' ],
      fields: {
        id: {
          type: 'String',
          primary: true,
          omitFrom: [ 'Input' ]
        },
        name: {
          type: 'String',
          nullable: false
        },
        email: {
          type: 'String',
          resolve: function () {
              // object resolve
          }
        },
        location: {
          Object: 'Location',
          Input: {
            type: 'String',
            nullable: false
          }
        }
      }
    }
  }
}
```

Creates

```
const User = new GraphQLObject({
  name: 'User',
  fields: {
    id: { type: new GraphQLNonNull(GraphQLString) },
    name: { type: new GraphQLNonNull(GraphQLString) },
    email: {
      type: GraphQLString,
      resolve: function () {
        // object resolve
      }
    },
    location: {
      type: Location
    }
  }
})

const UserInput = new GraphQLInputObjectType({
  name: 'UserInput',
  fields: {
    name: { type: new GraphQLNonNull(GraphQLString) },
    email: { type: GraphQLString },
    location: {
      type: new GraphQLNonNull(GraphQLString)
    }
  }
})
```