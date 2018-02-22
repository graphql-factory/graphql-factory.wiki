This document provides a specification that can be followed to provide relations/associations in GraphQL Factory built models using directives `hasOne`, `belongsTo`, `hasMany`, and `belongsToMany`. The inspiration for the specification comes from [Bookshelf.js](http://bookshelfjs.org/#associations).

## Quick Reference
* one-to-one
  * [belongsTo](#belongsto)
  * [hasOne](#hasone)
* one-to-many
  * [belongsTo](#belongsto)
  * [hasMany](#hasmany)
* many-to-many
  * [belongsToMany](#belongstomany)

## hasOne

**Overview**

This relation defines a one-to-one relationship/association. The directive should be applied on a field in a type that is backed by a dataset. The field this directive is applied to should map to a key in the dataset who's value is the id/foreignKey of the associated type and is not a list/array type.

At a high level, the id of the related type should be stored in this type's dataset as a non-list value on a field that has this directive applied.

**Arguments**
* **foreignKey** {`String`} - The name of the id field for the associated type. If omitted, the `@id` directive should be used, otherwise the `id` field. If not `foreignKey` settings, `@id` directive, or `id` field are found on the related model, an `Error` should be thrown stating that one of the three is required for this directive.

**Resolvers**
* **Query** - The queries used to handle populating the nested type should return a single object.
* **Mutation** - Creating nested objects should include a complete type. Updating a nested object should include the ID

**Example**
In this example the type `Foo` has the relation defined which means that in the dataset the bar field will contain an `ID` for one `Bar` object

```js
# GraphQL Definition
type Foo {
  id: ID! @id
  name: String!
  bar: Bar @hasOne
}
type Bar {
  id: ID! @id
  name: String
}

// Example Dataset
const Foo = [
  {
    id: 'foo1',
    name: 'Foo',
    bar: 'bar1'
  }
]
const Bar = [
  {
    id: 'bar1',
    name: 'Bar'
  }
]
```

## belongsTo

This relation

## hasMany

This relation

## belongsToMany

This relation