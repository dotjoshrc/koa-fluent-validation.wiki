Each context function is added to the Koa 2 context and is available in routes and middleware for any request.

* A bodyparser is **required** to use `validateBody()`. If you aren't using one, I suggest using [koa-bodyparser](https://github.com/koajs/bodyparser).

* A router is **required** to use `validateParams()`. If you aren't using one, I suggest using [koa-router](https://github.com/alexmingoia/koa-router).

### #validateBody(validatorSetup: Object, filterSetup: Object)
Validates the incoming body based on the structure and validators given.

```js
ctx.validateBody({
    firstName: v().required()
});
```

### #validateParams(validatorSetup: Object, filterSetup: Object)
Validates the incoming parameters based on the structure and validators given.

```js
ctx.validateParams({
    firstName: v().required()
});
```

### #validateQuery(validatorSetup: Object, filterSetup: Object)
Validates the incoming query string values based on the structure and validators given.

```js
ctx.validateQuery({
    firstName: v().required()
});
```

### #validateHeaders(validatorSetup: Object, filterSetup: Object)
Validates the incoming header values based on the structure and validators given.

```js
ctx.validateHeaders({
    'x-my-token': v().required().uuid()
});
```

### #validationErrors: Object
This is a variable that is set in the event of a failed validation. It is an object that contains keys and messages for the values that failed validation.

In the example below there is a top level property and an example of a response if an object of address and line1 is required.

**Example JSON Response:**
```js
{
    "firstName": "Value is required.",
    "address.line1": "Value is required."
}
```
