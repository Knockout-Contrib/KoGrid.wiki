####If you have your own custom templates, please add to this!####
***
###Basic Editable Cell Template###

```html
<input type="text" data-bind="value: $parent.entity[$data.field]" style="width: 80px"/>
```

***
###Editable Only When Selected Template###
```html
<input type="text" data-bind="attr:{ readonly : !$parent.selected() },value: $parent.entity[$data.field]"/>
```
***
###Change cell color based on other property###
```html
<div type="text" data-bind="style:{ 'background-color' : $parent.entity['hasError'] ? 'red' : 'green' }, text: getProperty($parent)"></div>
```
***