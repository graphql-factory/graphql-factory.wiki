Often there are objects that share the same fields. In order to minimize redundant configuration, `graphql-factory` allows you to define re-usable fields in the [`FactoryDefinitionObject`](https://github.com/bhoriuchi/graphql-factory/wiki/Definition#factorydefinitionobject) under the `fields` property using a [`FactoryFieldBundleMap`](https://github.com/bhoriuchi/graphql-factory/wiki/Definition#factoryfieldbundlemap) and apply them using the `extendFields` option of factory object types that have a `fields` property (`Object`, `Input`, & `Interface`)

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
Then two types are defined. The `User` type extends both bundles by setting the `extendFields` property to an array of bundle names. Note that there is no `fields` property in the `User` definition because all of its fields are included in the two bundles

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