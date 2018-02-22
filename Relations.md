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

This relation defines a one-to-one relationship/association. The directive should be applied on a field in a type that is backed by a dataset. The field this directive is applied to should map to a key in the dataset who's value is the id/foreignKey of the associated type and is NOT a list/array type.

**TLDR**
At a high level, the id of the related type should be stored in this type's dataset as a non-list value on a field that has this directive applied.

**Arguments**
* **on** {`String!`} - The name of the related field (foreignKey) for the associated type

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
  bar: Bar @hasOne(on: "id")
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

**Overview**

This relation provides a one-to-one and/or one-to-many relationship/association. The directive should be applied on a field in a type that is backed by a dataset. The field this directive is applied to should reference a value in the source argument, meaning that its foreignKey/id is stored in another type's dataset.

To distinguish between wether to return a single or multiple results, this directive should determine if the parent field type is a list or named type. The `getNullableType` utility should be used to strip `GraphQLNonNull` from the type before examining the parent field type.

**TLDR**
At a high level, the nested types foreignKey is stored in the parent type.

**Arguments**
* **type** {`String!`} - The parent field's named type for this relation. Since multiple parent types can reference the same nested type, this field is required to determine if the relation is applicable to the current operation
* **on** {`String!`} - The key in the parent type to look for the current types value using the field the relation is applied to

**Example**

```js
# GraphQL Definition
type Foo {
  id: ID! @id
  name: String!
  bar: Bar
}
type Bar {
  id: ID! @id @belongsTo(
    type:"Foo",
    on: "bar"
  )
  name: String!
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

## hasMany

**Overview**

This relation provides a one-to-many relationship/association. The directive should be applied on a field in a type that is backed by a dataset. The directive should be applied on a field in a type that is backed by a dataset. The field this directive is applied to should map to a key in the dataset who's value is the id/foreignKey of the associated type and IS a list/array type. This relation is essentially the same as the `hasOne` relationship except that it returns a list type.

**Arguments**
* **on** {`String!`} - The name of the related field (foreignKey) for the associated type

## belongsToMany

developing...