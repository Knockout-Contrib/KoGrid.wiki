####If you have your own custom templates, please add to this!####
***
###Basic Editable Cell Template###

```html
<script type="text/html" id="editCellTmpl">
    <div data-bind="kgCell: $cell" >
        <input type="text" data-bind="value: $cellValue" style="width: 80px"/>
    </div>
</script>
```
Author: [Eric M Barnard](https://github.com/ericmbarnard)
***
###Editable Only When Selected Template###
```html
<script type="text/html" id="editableCellTemplate">
    <div data-bind="if: selected, kgCell: $cell" class="$cellClass">
        <input type="text" data-bind="value: $cellValue"/>
    </div>
     <div data-bind="ifnot: selected, kgCell: $cell" class="$cellClass">
        <span data-bind="text: $cellValue"></span>
    </div>
</script>
```
Author: [Eric M Barnard](https://github.com/danroot)
***