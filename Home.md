# EasyForm
**Form generator for [React](#) with schema and validation support**

With EasyForm generating forms in React gets as easy as pie. Just provide a simple schema model with type and validation rules and the form gets generated automatically. 

For more advanced use-cases you can fine tune every single aspect of your form by providing its own structure.


## Features

- [ ] Quickly generate forms based on provided data schema
- [ ] Form field validation functions
- [ ] Nested objects and array handling
- [ ] Fine grained hooks to all actions
- [ ] Custom form field types
- [ ] [SimpleSchema](/aldeed/meteor-simple-schema) and [Collection2](/aldeed/meteor-collection2) for [Meteor](/meteor/meteor) support with insert, update and delete actions

## Installation

```CoffeeScript
$ npm install easyform 
```

## Basic Usage

Before rendering your first form you have to define a schema. Based on that schema EasyForm will automatically render your form. EasyForm supports multiple [schema types](#). Let's start with the most basic schema syntax:

```js
var schema = {
  title: {
    type: String,
    label: "Title"
  }
}
```

To actually show your first form you just have to render the EasyForm component with your attached schema, like this:

```jsx
<EasyForm schema=schema />
```

**Easy as pie, right?** Wanna get more sophisticated? 

## Advanced Usage



### Input Field Types

EasyForm support by default all HTML5 input field types and you may add your own field types. By default those input field types are supported:

* button
* color
* contenteditable
* date
* datetime
* datetime-local
* email
* file
* hidden
* image
* month
* number
* password
* radio
* range
* reset
* search
* select
* submit
* tel
* text
* textarea
* time
* url
* week


## Advanced Options

## Meteor Support

EasyForm understands the concept of Meteor collections by default. If you provide a collection with a SimpleSchema or Collection2 schema attached it will automatically generate the necessary input fields and handle insert, update and delete actions.