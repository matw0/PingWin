# Development instructions

Use PingWin in UI and documentation and `pingwin` for crate and binary. Preserve the existing penguin mascot. Use focused feature branches and one independent reviewer per milestone. Keep real reports, credentials, host identifiers and local paths out of commits. Preserve synthetic fixtures. After source import verify cargo fmt --all -- --check, cargo clippy --all-targets -- -D warnings, cargo test, and cargo build. Commands are proposed until verified. Record handoffs in docs/milestones.
