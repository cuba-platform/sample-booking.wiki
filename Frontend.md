### How to's

#### Pass some data to nested components

The only way to propagate an object to nested components without any
state-management is to set this object directly to nested component.

![Pass data to nested](./img/pass_object_to_nested.png)

#### Manual CRUD operations

To be able to save or delete entity manually a component class should extend
`CubaAppAwareBehavior`:

`class MyComponent extends Polymer.mixinBehaviors([CubaAppAwareBehavior], Polymer.Element) {...}`

General use-cases are:

- create/update entity: `this.app.commitEntity('booking$Category', category)`. Returns a promise.
- delete entity: `this.app.deleteEntity('booking$Category', categoryId)`. Returns a promise.

A new entity will be created if passed object has no `id`.

![Manual CRUD](./img/manual_CRUD.png)

#### Promises

Promises can be chained, but they also can be composed and created manually:

![Promise](./img/promise.png)

In this example we resolve current operation when the composite operation 
is resolved or immediately depending on the value of `demoMode` property.