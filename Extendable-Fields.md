Often there are objects that share the same fields. In order to minimize redundant configuration, `graphql-factory` allows you to define re-usable fields in the [`FactoryDefinitionObject`](https://github.com/bhoriuchi/graphql-factory/wiki/Definition#factorydefinitionobject) under the `fields` property using a [`FactoryFieldBundleMap`](https://github.com/bhoriuchi/graphql-factory/wiki/Definition#factoryfieldbundlemap) and apply them using the `extendFields` option of factory object types that have a `fields` property (Object, Input, & Interface)

### Example

