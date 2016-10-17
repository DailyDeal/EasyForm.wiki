The text field input handles single-line text entered by the user and it's the default field type of EasyForm. If there is no field type definition in your schema or the defined field type is not recognized it will fallback to this field type.

## Schema Definition

```js 
{ 
  type: 'text' // or: String
}
```

## Advanced Usage

```jsx
<EasyInput type='text'>
```

|Option|Type|Description|
|------|----|-----------|
|name|`String`|Specifies the name of the element|
|label|`String`|Specifies the label generated next to the input field|
|class|`String`|Specifies one or more classnames for an element (refers to a class in a style sheet)|
|value|`String`|Specifies the value of the element|
|defaultValue|`String`|Specifies the value of the element if there is no value provided|
|placeholder|`String`|Specifies a short hint that describes the expected value of the element|
|autocomplete|`Boolean`|Specifies whether the input element should have autocomplete enabled|
|autofocus|`Boolean`||
|disabled|`Boolean`||
|maxLength|`Number`||
|pattern|`RegEx`||
|readyOnly|`Boolean`||
|required|`Boolean`||
|size|`Number`||
|actions|`Object`|`{ onclick: function(event) {} }`|


