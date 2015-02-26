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
###Span when not selected, Editable when selected###
```html
<div>
  <input type="text" data-bind="visible: $parent.selected(), value: $parent.entity[$data.field]" />
  <span data-bind="visible: !$parent.selected(), text: $parent.entity[$data.field]"></span>
</div>
```
***
###Change cell color based on other property###
```html
<div type="text" data-bind="style:{ 'background-color' : $parent.entity['hasError'] ? 'red' : 'green' }, text: getProperty($parent)"></div>
```
***

###Editable checkbox###
```html
<input type="checkbox" data-bind="checked: $parent.entity[$data.field], attr:{'class': 'kgCellText colt' + $index)}"/>
```
You have to set **afterSelectionChange** to **true** in the GridOptions, so the click propagates to the checkbox.
***

###Date Format Cell Template###
```html
<div data-bind="attr: { \'class\': \'kgCellText colt\' + $index()}, html: $.format.date($data.getProperty($parent), \'dd/MM/yyyy\')"/>
```
You have to include the jQuery Date Format library [dateFormat](https://github.com/phstc/jquery-dateFormat).
***

###Date Format To Local Time Cell Template###
```html
<div data-bind="attr: { \'class\': \'kgCellText colt\' + $index()}, html: $.format.date(new Date($data.getProperty($parent)), \'dd/MM/yyyy hh:mm:ss a\')"/>
```
You have to include the jQuery Date Format library [dateFormat](https://github.com/phstc/jquery-dateFormat).  Notice also that we must first pass the date/time into Date(), otherwise the timezone is not calculated correctly (example date: "2015-02-13T23:00:53Z").
***
