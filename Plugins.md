In `graphql-factory` a plugin is simply an external [`FactoryDefinitionObject`](./Definition#factorydefinitionobject) that is merged into the main definition to create a single object that the `make` method will use to create a [`FactoryLib`](./Definition#factorylib)

Multiple plugins can be specified in a single call to `plugin` by passing an array of [`FactoryDefinitionObject`](./Definition#factorydefinitionobject)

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

