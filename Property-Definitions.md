## Possible Property Definitions

<details>
  <summary>prop: Number</summary>
  <p>This will call `types.maybe(Number)`</p>
  <p>types.maybe creates an object like `{ [can.new]: function(), schema: {}}`</p>
</details>


<details>
  <summary>prop: type.MaybeNumber</summary>
  <p>You can pass a type that has a `can.new` and `can.isMember` Symbol, like those in `can-data-types`.</p>
</details>