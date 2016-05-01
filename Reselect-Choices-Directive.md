```html
<reselect-choices
    options="option in simple.mocks.single"
    remote="simple.remoteOptions">
        <span ng-bind="option"></span>
</reselect-choices>
```

| attributes | description | value | required |
|---|---|---|---|
| `options` | Angular expression for repeating choices | expression | Yes |
| `remote`  | Object to define endpoint, params, and returned data | object | No |


