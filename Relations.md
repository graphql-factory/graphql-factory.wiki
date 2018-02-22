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
* `type` {String!} - The name of the related type
* `foreignKey` {String} - The name of the id field for the associated type. If omitted, the `@id` directive should be used, otherwise the `id` field. If not `foreignKey` settings, `@id` directive, or `id` field are found on the related model, an `Error` should be thrown stating that one of the three is required for this directive.

## belongsTo

This relation

## hasMany

This relation

## belongsToMany

This relation