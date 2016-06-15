The function store is a JavaScript object that is part of the [`FactoryDefinitionObject`](https://github.com/bhoriuchi/graphql-factory/wiki/Definition#factorydefinitionobject) that holds a map of functions. Functions in the store can be referenced by their name in type definitions. This allows for a clean type definition. You may also mix and match using the function store and defining functions directly on type definitions.

### Example

Define a function in the functions property of a definition and reference it by name in a mutation
```
let definition = {
  functions: {
    CreateUser() {
      // code
    }
  },
  types: {
    UserMutation: {
      fields: {
        create: {
          type: 'User',
          resolve: 'CreateUser'
        }
      }
    }
  }
}
```