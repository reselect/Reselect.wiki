```html

<reselect
  ng-model="simple.value">
  <reselect-choices
    options="option in simple.mocks.single">
      <span ng-bind-html="option | rshighlight : $reselect.search_term"></span>
  </reselect-choices>
</reselect>

```