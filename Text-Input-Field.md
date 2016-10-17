The text field input handles single-line text entered by the user and it's the default field type of EasyForm. If there is no field type definition in your schema or the defined field type is not recognized it will fallback to this field type.

## Basic Usage

```js 
{ 
  firstname : {
    type: 'text'
    label: 'Firstname'
  }
}
```

```jsx
<EasyInput name='firstname'>
```

## Advanced Usage

```jsx
<EasyInput name='firstname' type='text' label='Firstname' value=value>
```

|Option|Type|Description|
|------|----|-----------|
|name|`String`|The name of the control, which is submitted with the form data.|
|label|`String`|The label represents a caption for an item in a user interface.|
|title|`String`|The title represents a caption for an item in a user interface.|
|className|`String`|Specifies one or more classnames for an element (refers to a class in a style sheet)|
|value|`String`|The initial value of the control.|
|defaultValue|`String`|Specifies the value of the element if there is no value provided|
|placeholder|`String`|A hint to the user of what can be entered in the control. The placeholder text must not contain carriage returns or line-feeds.|
|autocomplete|`Boolean`|This attribute indicates whether the value of the control can be automatically completed by the browser.|
|autofocus|`Boolean`|This Boolean attribute lets you specify that a form control should have input focus when the page loads, unless the user overrides it, for example by typing in a different control. Only one form element in a document can have the autofocus attribute, which is a Boolean. It cannot be applied if the type attribute is set to hidden (that is, you cannot automatically set focus to a hidden control).|
|disabled|`Boolean`|This Boolean attribute indicates that the form control is not available for interaction. In particular, the click event will not be dispatched on disabled controls. Also, a disabled control's value isn't submitted with the form.|
|maxLength|`Number`|This attribute specifies the maximum number of characters (in Unicode code points) that the user can enter. It can exceed the value of the size attribute. If it is not specified, the user can enter an unlimited number of characters. Specifying a negative number results in the default behavior; that is, the user can enter an unlimited number of characters. The constraint is evaluated only when the value of the attribute has been changed.|
|minLength|`Number`|This attribute specifies the minimum number of characters (in Unicode code points) that the user can enter.|
|hidden|`Boolean`||
|autosave|`Boolean`||
|spellcheck|`Boolean`|Setting the value of this attribute to `true` indicates that the element needs to have its spelling and grammar checked. The value `false` indicates that the element should not be checked.|
|tabindex|`Number`|The position of the element in the tabbing navigation order for the current document.|
|pattern|`RegEx`|A regular expression that the control's value is checked against. The pattern must match the entire value, not just some subset. Use the `title` attribute to describe the pattern to help the user.|
|readyOnly|`Boolean`|This Boolean attribute indicates that the user cannot modify the value of the control.|
|required|`Boolean`|This attribute specifies that the user must fill in a value before submitting a form.|
|style|Object||
|size|`Number`|The initial size of the control. This value is in an integer number of characters. In addition, the size must be greater than zero. If you don't specify a size, a default value of 20 is used.|
|actions|`Object`|`{ onClick: function(event) {} }`|

## Validation 
...


