Often there are objects that share the same fields. In order to minimize redundant configuration, `graphql-factory` allows you to define re-usable fields in the [`FactoryDefinitionObject`](https://github.com/bhoriuchi/graphql-factory/wiki/Definition#factorydefinitionobject) under the `fields` property using a [`FactoryFieldBundleMap`](https://github.com/bhoriuchi/graphql-factory/wiki/Definition#factoryfieldbundlemap) and apply them using the `extendFields` option of factory object types that have a `fields` property (`Object`, `Input`, & `Interface`)

* [Basic Example](https://github.com/bhoriuchi/graphql-factory/wiki/Extendable-Fields#basic-example)
* [Extended Field Override Example](https://github.com/bhoriuchi/graphql-factory/wiki/Extendable-Fields#extended-field-override-example)

### Basic Example

Create a definition with a [`FactoryFieldBundleMap`](https://github.com/bhoriuchi/graphql-factory/wiki/Definition#factoryfieldbundlemap) in the fields property, then define types that extend that bundle

```
let definition = {
  fields: {
    Entity: {
      id: { type: 'String', nullable: false },
      name: 'String'
    },
    Email: {
      email: { type: 'String', nullable: false }
      secondaryEmail: 'String'
    }
  },
  types: {
    User: {
      extendFields: ['Entity', 'Email']
    },
    Group: {
      extendFields: 'Entity',
      fields: {
        users: ['User']
      }
    }
  }
}
```

### Breakdown

First, two reusable bundles are defined for `Entity` and `Email`

```
fields: {
  Entity: {
    id: { type: 'String', nullable: false },
    name: 'String'
  },
  Email: {
    email: { type: 'String', nullable: false }
    secondaryEmail: 'String'
  }
}
```
Then two types are defined. The `User` type extends both bundles by setting the `extendFields` property to an array of bundle names. Note that there is no `fields` property in the `User` definition because all of its fields are included in the two bundles. Behind the scenes, the Bundles are being merged into the type definition in the order they are defined so if two bundles share the same field name, the last bundle in the `extendFields` value will overwrite any previous

```
User: {
  extendFields: ['Entity', 'Email']
}
```
The `Group` type only extends one of the bundles so the `extendFields` property can simply be the bundle name. Also note that since the `Entity` bundle does not contain all of the fields the `Group` type requires, that the `fields` property is present and contains an additional field
```
Group: {
  extendFields: 'Entity',
  fields: {
    users: ['User']
  }
}
```

### Extended Field Override Example

Because two types share the same field names does not always mean they share the same type or type options. Because of this you can optionally specify a property override object to a field in the `extendFields` property of a type definition.

Building off of the Basic Example; if it is desired to use the same function for creating both `User` and `Group` types, a bundle for the create field can be defined and the type definitions can override the type property of the field config so that `User` returns a `User` object and `Group` returns a `Group` object after creation
```
let definition = {
  fields: {
    Entity: {
      id: { type: 'String', nullable: false },
      name: 'String'
    },
    Email: {
      email: { type: 'String', nullable: false }
      secondaryEmail: 'String'
    },
    EntityMutation: {
      create: {
        type: 'String',
        resolve: createEntity
      }
    }
  },
  types: {
    User: {
      extendFields: ['Entity', 'Email']
    },
    Group: {
      extendFields: 'Entity',
      fields: {
        users: ['User']
      }
    },
    UserMutation: {
      extendFields: {
        EntityMutation: {
          create: {
            type: 'User'
          }
        }
      }
    },
    GroupMutation: {
      extendFields: {
        EntityMutation: {
          create: {
            type: 'Group'
          }
        }
      }
    }
  },
  schemas: {
    ...
  }
}
```

### Breakdown

First a bundle is defined for `EntityMutation` which contains a create field definition that uses the generic `createEntity` function to create a record in the database. Note that a type is defined but does not need to be as long as all types extending the bundle provide an override for the type property

```
EntityMutation: {
  create: {
    type: 'String',
    resolve: createEntity
  }
}
```

Then define two mutation objects that extend the `EntityMutation` bundle and override the type with their type

```
UserMutation: {
  extendFields: {
    EntityMutation: {
      create: {
        type: 'User'
      }
    }
  }
},
GroupMutation: {
  extendFields: {
    EntityMutation: {
      create: {
        type: 'Group'
      }
    }
  }
}
```
