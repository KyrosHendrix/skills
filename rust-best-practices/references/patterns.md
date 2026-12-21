# Rust patterns

Rust 2024 (`cargo clippy --all-targets -- -D warnings`). See [type-system-discipline](../../principles/type-system-discipline.md) and [boundary-discipline](../../principles/boundary-discipline.md).

## Enums & exhaustiveness

```rust
enum DiffState { Loading, Ready(String), Failed(String) }

fn render(state: &DiffState) -> String {
    match state {
        DiffState::Loading => String::from("Loading..."),
        DiffState::Ready(diff) => diff.clone(),
        DiffState::Failed(err) => format!("Error: {err}"),
    }
}
```

Keep independent options as struct fields. Avoid `_ =>` on owned enums so new variants fail compilation.

## Newtypes & same-type args

```rust
mod domain {
    #[derive(Debug, Clone, PartialEq, Eq, Hash)]
    pub struct AgentId(String);

    impl AgentId {
        pub fn parse(raw: &str) -> Result<Self, &'static str> {
            let t = raw.trim();
            if t.is_empty() || !t.bytes().all(|b| b.is_ascii_alphanumeric() || b == b'-') {
                return Err("invalid agent id");
            }
            Ok(Self(t.to_owned()))
        }
        pub fn as_str(&self) -> &str { &self.0 }
    }
}

struct Transfer { source: domain::AgentId, target: domain::AgentId, amount_cents: u64 }
```

Don't derive `Deserialize` directly on validated newtypes. Use structs for same-type args (Rust lacks keyword args); use distinct types if swaps must fail compilation.

## Constructive totals & checked math

```rust
use std::num::{NonZeroU32, TryFromIntError};
use std::time::{Duration, SystemTime};

struct NonEmpty<T> { head: T, tail: Vec<T> }
struct Booking { start: SystemTime, duration: Duration, seats: NonZeroU32 }

impl Booking {
    fn end(&self) -> Option<SystemTime> { self.start.checked_add(self.duration) }
}

fn total(prices: &[u64]) -> Option<u64> { prices.iter().copied().try_fold(0, u64::checked_add) }
fn maybe_first(prices: &[u64]) -> Option<u64> { prices.first().copied() }
fn record_count(items: &[String]) -> Result<u16, TryFromIntError> { u16::try_from(items.len()) }

fn exact_count(value: f64) -> Option<u32> {
    if !(0.0..=f64::from(u32::MAX)).contains(&value) || value.fract() != 0.0 {
        return None;
    }
    Some(value as u32)
}
```

Use `NonZeroU32` for positive counts (`NonZeroI32` allows negatives).

## Boundary parsing & DTO conversion

```rust
use std::num::NonZeroU16;
use serde::Deserialize;

#[derive(Deserialize)]
#[serde(deny_unknown_fields)]
struct RawConfig { host: String, port: u16 }

#[derive(Deserialize)]
#[serde(try_from = "RawConfig")]
struct ServerConfig { host: String, port: NonZeroU16 }

impl TryFrom<RawConfig> for ServerConfig {
    type Error = &'static str;
    fn try_from(raw: RawConfig) -> Result<Self, Self::Error> {
        let host = raw.host.trim();
        if host.is_empty() { return Err("empty host"); }
        let port = NonZeroU16::new(raw.port).ok_or("port must be non-zero")?;
        Ok(Self { host: host.to_owned(), port })
    }
}
```

Reject unknown keys in closed configs; allow extra fields in extensible wire formats. Convert generated wire structs with `TryFrom` rather than hand-copying parallel structs.

## Typed errors, borrows & paths

```rust
use std::{io, path::{Path, PathBuf}};
use thiserror::Error;

#[derive(Debug, Error)]
pub enum ConfigError {
    #[error("read {path}")]
    Read { path: PathBuf, #[source] source: io::Error },
    #[error("invalid port in {path}: {raw:?}")]
    InvalidPort { path: PathBuf, raw: String },
}

pub fn load_config(path: impl AsRef<Path>) -> Result<String, ConfigError> {
    read_utf8(path.as_ref())
}

fn read_utf8(path: &Path) -> Result<String, ConfigError> {
    std::fs::read_to_string(path).map_err(|source| ConfigError::Read { path: path.to_path_buf(), source })
}

fn has_tag(needle: &str, tags: &[String]) -> bool { tags.iter().any(|t| t == needle) }
```

Use `anyhow`/`eyre` in apps and tests. Shorten borrows before cloning.

## Closed sets (`FromStr`)

```rust
use std::str::FromStr;

#[derive(Copy, Clone, Debug, PartialEq, Eq)]
enum Mode { Fast, Safe }

impl FromStr for Mode {
    type Err = String;
    fn from_str(raw: &str) -> Result<Self, Self::Err> {
        match raw.trim().to_ascii_lowercase().as_str() {
            "fast" => Ok(Self::Fast),
            "safe" => Ok(Self::Safe),
            _ => Err(raw.to_owned()),
        }
    }
}
```

## Isolated `unsafe` & clippy

```rust
use std::ffi::CString;
use std::os::raw::c_char;

unsafe extern "C" { fn strlen(s: *const c_char) -> usize; }

pub fn c_byte_len(text: &str) -> Option<usize> {
    let c_text = CString::new(text).ok()?;
    // SAFETY: `CString::as_ptr` is valid and NUL-terminated for this call.
    Some(unsafe { strlen(c_text.as_ptr()) })
}

fn host_port(raw: &str) -> Option<String> {
    let (host, port_str) = raw.split_once(':')?;
    let Ok(port) = port_str.parse::<u16>() else { return None };
    Some(format!("{host}:{port}"))
}

#[expect(clippy::cast_possible_truncation, reason = "clamped to u8::MAX")]
fn clamp_byte(value: u32) -> u8 { value.min(u32::from(u8::MAX)) as u8 }
```

On MSRV < 1.81, use `#[allow(...)]` with a comment.

## Real tests & `tracing`

```rust
use std::io;
use std::path::Path;

pub fn count_rows(path: &Path) -> io::Result<usize> {
    let text = std::fs::read_to_string(path)?;
    Ok(text.lines().filter(|l| !l.trim().is_empty()).count())
}

#[cfg(test)]
mod tests {
    use super::count_rows;

    #[test]
    fn skips_blank_lines() {
        let dir = tempfile::tempdir().unwrap();
        let file = dir.path().join("rows.csv");
        std::fs::write(&file, "a\n\nb\n").unwrap();
        assert_eq!(count_rows(&file).unwrap(), 2);
    }
}
```

Emit structured fields with `tracing::info!(imported, file = %path.display(), "imported rows")`. Init subscriber once in `main`; reserve `println!` for CLI output.
