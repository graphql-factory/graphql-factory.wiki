There may be a need to leverage existing types from an external library (e.g. [`custom-graphql-datetype`](https://github.com/soundtrackyourbrand/graphql-custom-datetype)). This can be done by adding a [`FactoryExternalTypeMap`](https://github.com/bhoriuchi/graphql-factory/wiki/Definition#factoryexternaltypemap) to the definition

### Example

Import an external type and import it into the configuration. Then use the type name in a definition

```
import CustomGraphQLDateType from 'custom-graphql-datetype'

let definition = {
  externalTypes: {
    DateType: CustomGraphQLDateType
  },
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