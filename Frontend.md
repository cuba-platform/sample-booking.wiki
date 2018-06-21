### General

#### Project Structure

The source code is located under `<project_root>/modules/polymer-client/` directory.
The general project structure is similar to projects created via `polymer-cli` tool.

Project-specific directories:

- `booking-calendar-view` - contains the calendar view itself, a dialog to edit booking
and `booking-calendar-data` component.
-  `booking-category` - contains a list view and a component for inline Category editing.
- `booking-events-calendar` - [jquery-week-calendar](https://github.com/themouette/jquery-week-calendar/) 
wrapped into Polymer component.
- `booking-resource` - the default set of components scaffolded by CUBA Studio to manage Resources.
- `resources-accordion` - a simple implementation of the Accordion component that is used in the menu
to group Resources by Categories.

#### Supported Devices

This sample correctly works only for desktops and tablets because of
the calendar component library used. 

#### Project Building

To support a majority of browsers, we use `es5-bundled` preset.

### How To's

#### Pass Some Data to Nested Components

The only way to propagate an object to nested components without any
state-management is to set this object directly to the nested component.

![Pass data to nested components](./img/pass_object_to_nested.png)

#### Manual CRUD Operations

To be able to save or delete entity manually, a component class should extend
`CubaAppAwareBehavior`:

`class MyComponent extends Polymer.mixinBehaviors([CubaAppAwareBehavior], Polymer.Element) {...}`

General use-cases are:

- create/update entity: `this.app.commitEntity('booking$Category', category)`
- delete entity: `this.app.deleteEntity('booking$Category', categoryId)`

Both methods return [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise).

If an object passed to the `commitEntity()` method does not have `id`, a new entity will be created.

![Manual CRUD](./img/manual_CRUD.png)

#### Promises

Promises can be chained, but they also can be composed and created manually:

![Promise](./img/promise.png)

In this example, we resolve current operation when the composite operation
is resolved or immediately depending on the value of `demoMode` property.

#### Custom Data Flow

In this sample, it is demonstrated how custom data flow can be implemented to transfer
data between four components:

- `booking-calendar-view`
- `booking-calendar-data`
- `booking-events-calendar`
- `booking-edit-dialog`

![Custom data flow](./img/custom_data_flow.png)

#### Load Data via REST Service

There is a component to load some data from [exposed REST Service](https://doc.cuba-platform.com/manual-6.9/rest_api_v2_services_config.html):
`cuba-service`. 

Its complete description can be found here: [cuba-elements.github.io](https://cuba-elements.github.io/cuba-elements/components/cuba-data/#cuba-service).

![cuba-service usage](./img/rest_service_usage.png)