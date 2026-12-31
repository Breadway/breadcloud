# Third-party components

* `bread-shared`, part of [Breadway/bread](https://github.com/Breadway/bread)
  (tag `v0.8.0`), MIT. It is a Cargo git dependency by the same author, not
  vendored source.
* Rust crates pinned in `Cargo.lock`, including `axum`, `tokio`, `sqlx` (with
  SQLite, public domain), `reqwest`, `quick-xml`, `blake3` and `tracing`,
  distributed under MIT, Apache-2.0 and BSD licences.
* The web UI in `crates/breadcloud-webui` is original code; no third-party
  JavaScript, CSS or images are vendored.
