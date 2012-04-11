#This is a Collection of Custom Cell Templates that you can re-use with KoGrid#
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