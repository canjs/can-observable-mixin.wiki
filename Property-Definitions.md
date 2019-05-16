## Possible Property Definitions

<details markdown="1">
  <summary>prop: Number</summary>
  <p>This will call <code>types.maybe(Number)</code></p>
  <p>types.maybe creates an object like <code>{ [can.new]: function(), schema: {}}</code></p>
</details>


<details>
  <summary>prop: type.MaybeNumber</summary>
  <p>You can pass a type that has a <code>can.new</code> and <code>can.isMember</code> Symbol, like those in <code>can-data-types</code>.</p>
</details>