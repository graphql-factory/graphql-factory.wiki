*documentation in progress*

When working with a resolve function it may be beneficial to have information about the schemas definition in order to make decisions on how to process data.

`graphql-factory` provides several utility functions to work with [`GraphQLResolveInfo`](http://graphql.org/docs/api-reference-type-system/#graphqlobjecttype) and also adds a `_factory` field to each schema that contains the following
```js
GraphQLSchema._factory = {
  key: string, // key name for the schema in the definition
  queryDef: object, // the object definition for the schemas query
  mutationDef: object, // the object definition for the schemas mutation
  subscriptionDef: object, // the object definition for the schemas subscription
}
```
The `_factory` field is 