This document provides a specification that can be followed to provide relations/associations in GraphQL Factory built models using the `@relation` directive. The specification outlines how to accomplish `one-to-one`, `one-to-many`, and `many-to-many` relationships.

---

## @relation

This directive will always be placed on a field in a type that is nested. This is because the graphql execution resolves nested fields top to bottom so a nested field has complete information about its parent where a parent does not have all the information about its children.

The directive should be placed on a field that is backed by a dataset that contains the foreignKey for the relationship. The foreignKey is a field in the parent that references the nested type. This is not limited to the nested type's id field.

**Arguments**

* **type** {`String!`} - The parent type containing for the relation
* **field** {`String!`} - The field in the parent that will be populated
* **key** {`String`} - Optional, if the key in the dataset does not match the field name the `key` argument can be used to specify where to extract the foreignKey value(s)

---

## one-to-one

A one-to-one relation is used when the parent field is a non-list type and only one `@relation` directive has been applied to the nested type

**Example**

```js
# GraphQL Definition
type Foo {
  id: ID! @id
  name: String!
  bar: Bar
}
type Bar {
  id: ID! @id @relation(
    type:"Foo",
    field: "bar"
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
  { id: 'bar1', name: 'Bar' }
]
```

---

## one-to-many

A one-to-many relation is used when the parent field is a list type and only one `@relation` directive has been applied to the nested type

**Example**

```js
# GraphQL Definition
type Foo {
  id: ID! @id
  name: String!
  bars: [Bar]
}
type Bar {
  id: ID! @id @relation(
    type:"Foo",
    field: "bars"
  )
  name: String!
}

// Example Dataset
const Foo = [
  {
    id: 'foo1',
    name: 'Foo',
    bars: [ 'bar1', 'bar2' ]
  }
]
const Bar = [
  { id: 'bar1', name: 'Bar1' },
  { id: 'bar2', name: 'Bar2' }
]
```

---

## many-to-many

A many-to-many relation is used when the parent field is a list type and more than one `@relation` directive has been applied to the nested type

**Example**

```js
# GraphQL Definition
type Foo {
  id: ID! @id
  name: String!
  bars: [Bar]
}
type Baz {
  id: ID! @id
  name: String!
  bars: [Bar]
}
type Bar {
  id: ID! @id @relation(
    type:"Foo",
    field: "bars"
  ) @relation (
    type:"Baz",
    field: "bars"
  )
  name: String!
}

// Example Dataset
const Foo = [
  {
    id: 'foo1',
    name: 'Foo',
    bars: [ 'bar1', 'bar2' ]
  }
]
const Baz = [
  {
    id: 'baz1',
    name: 'Baz1',
    bars: [ 'bar2' ]
  }
]
const Bar = [
  { id: 'bar1', name: 'Bar1' },
  { id: 'bar2', name: 'Bar2' }
]
```

