**Since v1.2.0**

Resolve middleware allows you to execute one or more global functions before or after a field resolve. This can be useful if there is a block of code that runs before every resolve (i.e. ACL checks) or after every resolve (i.e masking sensitive data)

Middleware is added in the `options` of the `make` method

#### Example

```js
var lib = factory.make(definition, {
  beforeResolve: [
    function (args, next) {
      // first before middleware
      next()
    },
    function (args, next) {
      // second before middleware
      next()
    }
  ],
  afterResolve: [
    function (args, result, next) {
      // first after middleware, modify prop1
      result.prop1 = null
      next(result)
    },
    function (args, result, next) {
      // second after middleware
      next()
    }
  ],
  beforeTimeout: 10000,
  afterTimeout: 2000
})
```

#### beforeMiddleware ( args:Object, next:Function )

Function that is called before the field resolve

* `args` - hash of arguments from the field resolve
  * `source`
  * `args`
  * `context`
  * `info`
* `next` - error first callback. if no arguments calls the next beforeMiddleware or field resolve if all middleware has run

#### afterMiddleware ( args:Object, result:*, next:Function )

* `args` - hash of arguments from the field resolve
  * `source`
  * `args`
  * `context`
  * `info`
* `result` - the result of the field resolve
* `next` - error first callback. if second argument is passed, value will be used as the result value for the graphql request