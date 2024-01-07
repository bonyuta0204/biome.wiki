## Execution of Lint
- entrypoint for linting is `traverse` method in `crates/biome_cli/src/execute/traverse.rs` 
- it calls `traversal` in `biome_fs` crates. ([document](https://docs.rs/biome_fs/latest/biome_fs/trait.FileSystem.html#tymethod.traversal))
- When called from cli, `biome_fs::OsFileSystem` is used. the `traversal` method is documented [here](https://docs.rs/biome_fs/latest/biome_fs/struct.OsFileSystem.html)
- the `traversal` method uses `rayon` crates for multi-threading.
- [`spawn`](https://github.com/biomejs/biome/blob/01ada2e0a543392cb70c71ecd10b0aa94091b6a3/crates/biome_fs/src/fs/os.rs#L122) in `biome_fs::OsFileSystem` handles each path. 
- in the spawn method, [`handle_file`](https://github.com/biomejs/biome/blob/a42f20257cc9fb15bc121975036d89ea838c7d00/crates/biome_cli/src/execute/traverse.rs#L630) method for `TraversalOption` is called. 
- in the handle_file, [`process_file`](https://github.com/biomejs/biome/blob/a42f20257cc9fb15bc121975036d89ea838c7d00/crates/biome_cli/src/execute/process_file.rs#L115) is called and the process handle given file.
- [`lint`](https://github.com/biomejs/biome/blob/a42f20257cc9fb15bc121975036d89ea838c7d00/crates/biome_cli/src/execute/process_file.rs#L234) method is called to lint a single file.
- in the `lint` method, `pull_diagnostics` is called for apply linting.
- the `pull_diagnostics` is defined [here](https://github.com/biomejs/biome/blob/b5f5c08b17e0a7e203dd57a7e47adc7e6f99d18c/crates/biome_service/src/workspace/server.rs#L460). 


## NOTE
- biome uses [`tracing`](https://docs.rs/tracing/latest/tracing/) crate for logging. 
- You can set `--log-level=debug|info|warn|error` to run biome with specified log level.