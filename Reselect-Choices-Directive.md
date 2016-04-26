```html
<reselect-choices
    options="option in simple.mocks.single"
    value="$choice">
        <span ng-bind="$choice"></span>
</reselect-choices>
```

| attributes | description | value | required |
|---|---|---|---|
| `options` | Angular expression for repeating choices | expression | Yes |
| `value` | The value of the choice. A context of `$choice` is given in the evaluation. `$choice` is the variable for each item in the array | expression | Optional |

