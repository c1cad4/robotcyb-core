[**◈ C1CAD4**](https://github.com/c1cad4)　/　`FIELD`　/　`RUST`

# robotcyb-core

**Choose a power policy from a battery reading.**

The demo sends 20% to `EnergyPolicy::from_battery_percent`. Compare the result with a full battery before wiring the policy to a device. The example operates entirely in memory.

```sh
cargo test --locked
cargo run --locked --example demo
```

---

[Demo](examples/demo.rs) · [Source](src/) · [Integration](docs/ECOSYSTEM.md) · [License](LICENSE)
