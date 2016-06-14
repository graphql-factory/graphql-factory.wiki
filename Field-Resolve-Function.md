The [`FactoryFieldResolveFn`](https://github.com/bhoriuchi/graphql-factory/wiki/Definition#factoryfieldresolvefn) is a [`GraphQLFieldResolveFn`](http://graphql.org/docs/api-reference-type-system/#graphqlobjecttype) that has had the [`FactoryLibDefinitions`](https://github.com/bhoriuchi/graphql-factory/wiki/Definition#factorylib) object bound to the `this` parameter. This allows you to access the compiled [`FactoryLibDefinitions`](https://github.com/bhoriuchi/graphql-factory/wiki/Definition#factorylib) properties inside the resolve which is useful for building resolve functions that handle multiple types/use-cases

**Note:** 

### Example

*See the [Globals Example](https://github.com/bhoriuchi/graphql-factory/wiki/Globals#example)*