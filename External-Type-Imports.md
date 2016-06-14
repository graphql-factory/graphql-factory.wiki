There may be a need to leverage existing types from an external library (e.g. [`custom-graphql-datetype`](https://github.com/soundtrackyourbrand/graphql-custom-datetype)). This can be done using the [`factory.registerTypes`](https://github.com/bhoriuchi/graphql-factory/wiki/API-Reference#registertypes--typemap-) method. The method allows you to provide a custom type name for the type so that you can reference it in a [`FactoryMixedTypeConfig`](https://github.com/bhoriuchi/graphql-factory/wiki/Definition#factorymixedtypeconfig)

### Example

Import an external type and import it into the configuration. Then use the type name in a definition

```
import * as graphql from 'graphql'
import GraphQLFactory from 'graphql-factory'
import CustomGraphQLDateType from 'custom-graphql-datetype'

let factory = GraphQLFactory(graphql)

factory.registerTypes({
  DateType: CustomGraphQLDateType
})

let definition = {
  types: {
    Log: {
      fields: {
        timestamp: 'DateType',
        message: 'String'
      }
    }
  }
}
```