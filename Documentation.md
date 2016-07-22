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
