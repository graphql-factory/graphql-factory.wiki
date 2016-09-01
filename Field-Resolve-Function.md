The [`FactoryFieldResolveFn`](./Definition#factoryfieldresolvefn) is a [`GraphQLFieldResolveFn`](http://graphql.org/docs/api-reference-type-system/#graphqlobjecttype) that has had the [`FactoryLibDefinitions`](./Definition#factorylib) object bound to the `this` parameter. This allows you to access the compiled [`FactoryLibDefinitions`](./Definition#factorylib) properties inside the resolve which is useful for building resolve functions that handle multiple types/use-cases

**Note:** In order to access globals, the [`FactoryFieldResolveFn`](./Definition#factoryfieldresolvefn) cannot be defined as an arrow function. That is because `graphql-factory` binds the [`FactoryLibDefinitions`](./Definition#factorylib) object to the function and cannot do so with arrow functions because of [`lexical this`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Functions/Arrow_functions#Lexical_this)

### Example

*See the [Globals Example](./Globals#example)*