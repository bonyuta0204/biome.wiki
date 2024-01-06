## Execution of Lint
- entrypoint for linting is `traverse` method in `crates/biome_cli/src/execute/traverse.rs` 
- it calls `traversal` in `biome_fs` crates. ([document](https://docs.rs/biome_fs/latest/biome_fs/trait.FileSystem.html#tymethod.traversal))
- When called from cli, `biome_fs::OsFileSystem` is used. the `traversal` method is documented [here](https://docs.rs/biome_fs/latest/biome_fs/struct.OsFileSystem.html)
- the `traversal` method uses `rayon` crates for multi-threading.