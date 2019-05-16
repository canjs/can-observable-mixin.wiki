## Possible Property Definitions

### Types

<details>
  <summary>type: Number</summary>
  <p>This will call <code>types.maybe(Number)</code></p>
  <p>types.maybe creates an object like <code>{ [can.new]: function(), schema: {}}</code></p>
</details>

<details>
  <summary>type: type.MaybeNumber</summary>
  <p>You can pass a type that has a <code>can.new</code> and <code>can.isMember</code> Symbol, like those in <code>can-data-types</code>.</p>
</details>

<details>
  <summary>type: Function</summary>
  <p>Passing a Function constructor so that we can differentiate between using a function to create a default value or having the default value to be a function.</p>
</details>


### Defaults

<details>
  <summary>default: Object</summary>
  <p>Currently in <code>can-define</code> this issues a warning about shared object.</p>
  <p>Should we <code>Object.create</code> or clone the object to prevent un-intended side-effects</p>
</details>
