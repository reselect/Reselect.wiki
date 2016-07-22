# Basic Usage

```html
<reselect
  ng-model="simple.value">
  <reselect-choices options="option in array">
      <span ng-bind-html="option | rshighlight : $reselect.search_term"></span>
  </reselect-choices>
</reselect>
```
# Reselect Directive

`reselect` is the main directive

```html
<reselect ng-model="scope.value" [attributes]></reselect>
```

### Attribute Options

| option | description | type | default |
|---|---|---|---|
| `allow-clear` | Display a clear button if `true` | Boolean | false |
| `reselect-options` | An object of reselect options | Object | {} |
| `ng-disabled` | Disable Reselect if `true` | Boolean | false |
| `ng-required` | Make Reselect required if `true` | Boolean | false |
| `ng-change` | Run a function when user selects a value | Function | |

**Reselect Options**

These are the available options for `reselect-options`

| option | description | type | default |
|---|---|---|---|
| allowClear | Display a clear button if `true` | Boolean | false |
| allowInvalid | If a function is defined, the function will be called when `reselect`'s model value gets changed to a value that does not exist in the choices. | Function | |
**Allow invalid example**
```js
{
    allowInvalid: function(invalidValue, done){
        // This function will call when an invalid value is detected
        
        if(invalidValue === 'Resolvable Value'){
            return 'Resolved Value';
        }else{
            return null;
        }
    }
}
```
