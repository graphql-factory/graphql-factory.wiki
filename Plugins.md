In `graphql-factory` a plugin is simply an external [`FactoryDefinitionObject`](https://github.com/bhoriuchi/graphql-factory/wiki/Definition#factorydefinitionobject) that is merged into the main definition to create a single object that the `make` method will use to create a [`FactoryLib`](https://github.com/bhoriuchi/graphql-factory/wiki/Definition#factorylib)

Multiple plugins can be specified in a single call to `plugin` by passing an array of [`FactoryDefinitionObject`](https://github.com/bhoriuchi/graphql-factory/wiki/Definition#factorydefinitionobject)

##### Example
```js
...

import UserPlugin from './plugins/User'
import GroupPlugin from './plugins/Group'

/*
Or
factory.plugin(UserPlugin)
factory.plugin(GroupPlugin)
*/

factory.plugin([UserPlugin, GroupPlugin])

Lib = factory.make({
  ...
})
```

