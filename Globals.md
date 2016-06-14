The globals object is used to provide custom data to a [`FactoryFieldResolveFn`](https://github.com/bhoriuchi/graphql-factory/wiki/Definition#factoryfieldresolvefn). The global data is a regular JavaScript object, and its contents are not restricted

Within a [`FactoryFieldResolveFn`](https://github.com/bhoriuchi/graphql-factory/wiki/Definition#factoryfieldresolvefn) the globals data is accessed via `this.globals`.

**Note:** In order to access globals, the [`FactoryFieldResolveFn`](https://github.com/bhoriuchi/graphql-factory/wiki/Definition#factoryfieldresolvefn) cannot be defined as an arrow function. That is because `graphql-factory` binds the [`FactoryLibDefinitions`](https://github.com/bhoriuchi/graphql-factory/wiki/Definition#factorylib) pbject to the function and cannot do so with arrow functions because of [`lexical this`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Functions/Arrow_functions#Lexical_this)

##### Example

Create a definition, add data to globals, and reference the global data in the resolve

```
let definition = {
  globals: {
    database: {
      server: 'db.domain.com'
    }
  },
  types: {
    User: {
      fields: {
        id: { type: 'String', nullable: false },
        name: 'String'
      }
    },
    UserQuery: {
      fields: {
        users: {
          type: ['User'],
          resolve() {
            return dbLib.connect(this.globals.database.server)
              .table('user').getAll()
          }
        }
      }
    }
  },
  schemas: {
    Users: {
      query: 'UserQuery'
    }
  }
}
```

##### Breakdown

The following defines a globals object for database
```
globals: {
  database: {
    server: 'db.domain.com'
  }
}
```

Then the globals database object is referenced by the `UsersQuery` field resolve
```
resolve() {
  return dbLib.connect(this.globals.database.server)
    .table('user').getAll()
}
```