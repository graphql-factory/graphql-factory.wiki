This document provides a specification that can be followed to provide relations/associations in GraphQL Factory built models using directives `has`, `belongsTo`, and `belongsToMany`. The inspiration for the specification comes from [Bookshelf.js](http://bookshelfjs.org/#associations) but reduces the amount of relations by taking advantage of information about the related types.

## Quick Reference
* one-to-one
  * [belongsTo](#belongsto)
  * [has](#has)
* one-to-many
  * [belongsTo](#belongsto)
  * [has](#has)
* many-to-many
  * [belongsToMany](#belongstomany)

## has

**Overview**

This relation defines a one-to-one relationship/association. The directive should be applied on a field in a type that is backed by a dataset. The field this directive is applied to should map to a key in the dataset who's value is the id/foreignKey of the associated type. If the field type is a list a `hasMany` relationship should be used, otherwise a `hasOne` relationship should be used. The only difference between `hasOne` and `hasMany` is that many returns a list of related objects and the dataset field also holds a list/array or foreign keys where `hasOne` contains a single value.

**TLDR**
At a high level, the ID or IDs of the related type should be stored in this type's dataset on a field that has this directive applied.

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

## belongsToMany

... developing

**Overview**

This relation provides a many-to-many relationship/association. It should create a new type that contains related values. This relation is required on multiple fields in different models in order generate a new type.

**Arguments**
* **type** {`String!`} - The type that is related
* **on** {`String!`} - The field on the related type the data in this field maps to
* **name** {`String`} - The join/connection name to use. Should be the same for other type/fields.

**Example**

```js
# GraphQL Definition
type User {
  id: ID! @id
  name: String!
  starred: Link @belongsToMany(type: "Link", on: "id")
}
type Link {
  id: ID! @id
  url: String!
  users: User @belongsToMany(type: "User", on: "id")
}
```