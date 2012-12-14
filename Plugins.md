Plugins have a single method "onGridInit" which has a single parameter which is the grid object

[ko-grid.js](https://github.com/ericmbarnard/KoGrid/blob/master/src/bindingHandlers/ko-grid.js)
```javascript
//initialize plugins.
$.each(grid.config.plugins, function (i, p) {
    if (typeof p.onGridInit === 'function')
        p.onGridInit(grid);
});
```
see [grid.js](https://github.com/ericmbarnard/KoGrid/blob/master/src/classes/grid.js) or [Existing Plugins](https://github.com/ericmbarnard/KoGrid/tree/master/plugins) for more details