* [`factory.make` ( `definition` )](https://github.com/bhoriuchi/graphql-factory/wiki/API-Reference#factorymake--definition-)

---

#### `factory.make` ( `definition` )
Creates types and schemas from a JSON definition and returns a library with types, schemas, and helper functios

**Parameters:**

&nbsp;&nbsp;`definition` {[`FactoryDefinitionObject`](https://github.com/bhoriuchi/graphql-factory/wiki/Definition#factorydefinitionobject)}
<br>&nbsp;&nbsp;&nbsp;&nbsp;An object containing the `globals`, `fields`, `types`, and `schemas`

**Returns:**

&nbsp;&nbsp;[`FactoryLib`](https://github.com/bhoriuchi/graphql-factory/wiki/Definition#factorylib)
<br>&nbsp;&nbsp;&nbsp;&nbsp;An object containing GraphQL objects and schema query helper functions