# Rust patterns

Rust 2024 (`cargo clippy --all-targets -- -D warnings`). See [type-system-discipline](../../principles/type-system-discipline.md) and [boundary-discipline](../../principles/boundary-discipline.md).

## Enums, newtypes & closed sets

```rust
use std::str::FromStr;
enum DiffState { Loading, Ready(String), Failed(String) }
fn render(s: &DiffState) -> String {
    match s { DiffState::Loading => "Loading...".into(), DiffState::Ready(d) => d.clone(), DiffState::Failed(e) => format!("Error: {e}") }
}
mod domain {
    #[derive(Debug, Clone, PartialEq, Eq, Hash)] pub struct AgentId(String);
    impl AgentId {
        pub fn parse(raw: &str) -> Result<Self, &'static str> {
            let t = raw.trim();
            if t.is_empty() || !t.bytes().all(|b| b.is_ascii_alphanumeric() || b == b'-') { return Err("invalid agent id"); }
            Ok(Self(t.to_owned()))
        }
        pub fn as_str(&self) -> &str { &self.0 }
    }
}
struct Transfer { source: domain::AgentId, target: domain::AgentId, amount_cents: u64 }
#[derive(Copy, Clone, Debug, PartialEq, Eq)] enum Mode { Fast, Safe }
impl FromStr for Mode {
    type Err = String;
    fn from_str(raw: &str) -> Result<Self, Self::Err> {
        match raw.trim().to_ascii_lowercase().as_str() { "fast" => Ok(Self::Fast), "safe" => Ok(Self::Safe), _ => Err(raw.to_owned()) }
    }
}
```

Keep independent options as struct fields; avoid `_ =>` on owned enums. Don't derive `Deserialize` on validated newtypes; use structs (or distinct types) for same-type args.

## Constructive totals & checked math

```rust
use std::{num::{NonZeroU32, TryFromIntError}, time::{Duration, SystemTime}};
struct NonEmpty<T> { head: T, tail: Vec<T> }
struct Booking { start: SystemTime, duration: Duration, seats: NonZeroU32 }
impl Booking { fn end(&self) -> Option<SystemTime> { self.start.checked_add(self.duration) } }
fn total(prices: &[u64]) -> Option<u64> { prices.iter().copied().try_fold(0, u64::checked_add) }
fn maybe_first(prices: &[u64]) -> Option<u64> { prices.first().copied() }
fn record_count(items: &[String]) -> Result<u16, TryFromIntError> { u16::try_from(items.len()) }
fn exact_count(v: f64) -> Option<u32> {
    ((0.0..=f64::from(u32::MAX)).contains(&v) && v.fract() == 0.0).then(|| v as u32)
}
```

Use `NonZeroU32` for positive counts (`NonZeroI32` allows negatives).

## Boundary parsing, typed errors & borrows

```rust
use std::{io, num::NonZeroU16, path::{Path, PathBuf}};
use serde::Deserialize;
use thiserror::Error;
#[derive(Deserialize)] #[serde(deny_unknown_fields)] struct RawConfig { host: String, port: u16 }
#[derive(Deserialize)] #[serde(try_from = "RawConfig")] struct ServerConfig { host: String, port: NonZeroU16 }
impl TryFrom<RawConfig> for ServerConfig {
    type Error = &'static str;
    fn try_from(raw: RawConfig) -> Result<Self, Self::Error> {
        let host = raw.host.trim();
        if host.is_empty() { return Err("empty host"); }
        Ok(Self { host: host.to_owned(), port: NonZeroU16::new(raw.port).ok_or("port must be non-zero")? })
    }
}
#[derive(Debug, Error)]
pub enum ConfigError {
    #[error("read {path}")] Read { path: PathBuf, #[source] source: io::Error },
    #[error("invalid port in {path}: {raw:?}")] InvalidPort { path: PathBuf, raw: String },
}
pub fn load_config(path: impl AsRef<Path>) -> Result<String, ConfigError> { read_utf8(path.as_ref()) }
fn read_utf8(path: &Path) -> Result<String, ConfigError> { std::fs::read_to_string(path).map_err(|source| ConfigError::Read { path: path.to_path_buf(), source }) }
```

Reject unknown keys in closed configs; allow extra fields in evolving wire formats. Convert generated wire structs with `TryFrom`. Use `anyhow`/`eyre` in apps/tests; borrow `&str`/`&[T]`/`&Path` internally.

## Isolated `unsafe`, clippy, real tests & `tracing`

```rust
use std::{ffi::CString, io, os::raw::c_char, path::Path};
unsafe extern "C" { fn strlen(s: *const c_char) -> usize; }
pub fn c_byte_len(text: &str) -> Option<usize> {
    let c_text = CString::new(text).ok()?;
    // SAFETY: `CString::as_ptr` is valid and NUL-terminated for this call.
    Some(unsafe { strlen(c_text.as_ptr()) })
}
#[expect(clippy::cast_possible_truncation, reason = "clamped to u8::MAX")]
fn clamp_byte(v: u32) -> u8 { v.min(u32::from(u8::MAX)) as u8 }
pub fn count_rows(path: &Path) -> io::Result<usize> { Ok(std::fs::read_to_string(path)?.lines().filter(|l| !l.trim().is_empty()).count()) }
#[test] fn skips_blank_lines() {
    let dir = tempfile::tempdir().unwrap(); let file = dir.path().join("rows.csv");
    std::fs::write(&file, "a\n\nb\n").unwrap(); assert_eq!(count_rows(&file).unwrap(), 2);
}
```

On MSRV < 1.81, use `#[allow(...)]` with a comment; prefer `let ... else` for fallible splits/parses. Emit structured `tracing::info!(imported, file = %path.display(), "imported rows")`, init subscriber once in `main`, and reserve `println!` for CLI output.
