## Execution of Lint
- entrypoint for linting is `traverse` method in `crates/biome_cli/src/execute/traverse.rs` 
- it calls `traversal` in `biome_fs` crates. ([document](https://docs.rs/biome_fs/latest/biome_fs/trait.FileSystem.html#tymethod.traversal))
