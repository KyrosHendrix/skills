# Rust patterns

Each recommended block passes `cargo clippy --all-targets -- -D warnings` in a Rust 2024 library with `#![allow(dead_code)]` for unused examples. Dependencies are `serde` with `derive`, `serde_json`, `thiserror`, `tracing` and `tempfile`. See [type-system-discipline](../../principles/type-system-discipline.md) and [boundary-discipline](../../principles/boundary-discipline.md).

## Enums over flag bags

Model exclusive states as enum variants with their own fields so contradictory states can't exist.

```rust
// Don't. loading = true and error = Some("x") can coexist.
struct DiffState {
    loading: bool,
    diff: Option<String>,
    error: Option<String>,
}
```

```rust
enum DiffState {
    Loading,
    Ready(String),
    Failed(String),
}

fn render(state: &DiffState) -> String {
    match state {
        DiffState::Loading => String::from("Loading..."),
        DiffState::Ready(diff) => diff.clone(),
        DiffState::Failed(error) => format!("Error: {error}"),
    }
}
```

`Ready` always has a diff and `Failed` always has an error. Keep independent options such as `compress: bool` and `destination: Option<PathBuf>` in a struct when all combinations are valid.

## Newtypes with private fields

Wrap semantic identifiers in a tuple struct whose inner field is private to its module. The compiler prevents swapping two IDs, and callers can construct one only through the validating parser.

```rust
mod domain {
    use std::fmt;

    #[derive(Debug, Clone, PartialEq, Eq, Hash)]
    pub struct AgentId(String);

    #[derive(Debug, Clone, PartialEq, Eq)]
    pub struct InvalidAgentId(String);

    impl fmt::Display for InvalidAgentId {
        fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
            write!(f, "invalid agent id: {:?}", self.0)
        }
    }

    impl std::error::Error for InvalidAgentId {}

    impl AgentId {
        pub fn parse(raw: &str) -> Result<Self, InvalidAgentId> {
            let trimmed = raw.trim();
            if trimmed.is_empty()
                || !trimmed
                    .bytes()
                    .all(|b| b.is_ascii_alphanumeric() || b == b'-')
            {
                return Err(InvalidAgentId(raw.to_owned()));
            }
            Ok(Self(trimmed.to_owned()))
        }

        pub fn as_str(&self) -> &str {
            &self.0
        }
    }
}

fn agent_url(id: &domain::AgentId) -> String {
    format!("/agents/{}", id.as_str())
}
```

Outside `domain`, `AgentId(raw)` fails to compile. Keep the module small and route other construction paths through `parse`. Deriving `Deserialize` directly on `AgentId` without a validating conversion would bypass the parser.

## Constructive modeling

Build the type from parts that are all legal instead of checking a loose type at runtime.

```rust
// Don't. Every caller must handle or forget the empty case.
fn first_winner(entries: &[String]) -> &str {
    assert!(!entries.is_empty(), "no entries");
    &entries[0]
}
```

```rust
use std::num::NonZeroU32;
use std::time::{Duration, SystemTime};

struct NonEmpty<T> {
    head: T,
    tail: Vec<T>,
}

impl<T> NonEmpty<T> {
    fn new(head: T, tail: Vec<T>) -> Self {
        Self { head, tail }
    }

    fn first(&self) -> &T {
        &self.head
    }

    fn len(&self) -> usize {
        1 + self.tail.len()
    }
}

type Pairs<T> = Vec<[T; 2]>;

struct Booking {
    start: SystemTime,
    duration: Duration,
    seats: NonZeroU32,
}

impl Booking {
    fn end(&self) -> Option<SystemTime> {
        self.start.checked_add(self.duration)
    }
}
```

`NonEmpty<T>` always has a head. A pair always has two elements. Use `NonZeroU32` for positive counts because `NonZeroI32::new(-1)` succeeds. `Duration` is non-negative, but the end can exceed the range of `SystemTime`. `checked_add` returns `None` on overflow.

## Simplest total type

A total function handles every input its signature accepts. Decide whether an empty slice is valid separately from whether the result fits.

```rust
struct NonEmpty<T> {
    head: T,
    tail: Vec<T>,
}

fn total(prices: &[u64]) -> Option<u64> {
    prices.iter().copied().try_fold(0, u64::checked_add)
}

fn first_price(prices: &NonEmpty<u64>) -> u64 {
    prices.head
}

fn maybe_first(prices: &[u64]) -> Option<u64> {
    prices.first().copied()
}
```

`total(&[])` returns `Some(0)`. `total(&[u64::MAX, 1])` returns `None` in both debug and release builds. Saturation would silently cap the price. `first_price` requires a head, while `maybe_first` accepts an empty slice and returns `None`.

## Panics and overflow

Use `Option` for ordinary absence. Use `Result` when callers need to distinguish missing input, invalid text and overflow.

```rust
// Don't. Panics on empty input, bad text, or overflow.
fn next_port(args: &[String]) -> u16 {
    let port: u16 = args[0].parse().unwrap();
    port + 1
}
```

```rust
use std::num::ParseIntError;

#[derive(Debug, PartialEq, Eq)]
enum PortError {
    Missing,
    Invalid(ParseIntError),
    Overflow,
}

fn next_port(args: &[String]) -> Result<u16, PortError> {
    let raw = args.first().ok_or(PortError::Missing)?;
    let port: u16 = raw.parse().map_err(PortError::Invalid)?;
    port.checked_add(1).ok_or(PortError::Overflow)
}
```

Reserve `.expect("invariant: ...")` for cases proven impossible by the lines immediately above. In `#[cfg(test)]` code, `.unwrap()` and `.expect()` are fine because a panic fails the test at the exact line.

## Numeric conversions

A narrowing `as` can silently change a value. Choose how to handle out-of-range or fractional input before converting.

```rust
// Don't. Silently wraps 70_000 to 4_464.
fn record_count(items: &[String]) -> u16 {
    items.len() as u16
}
```

```rust
use std::num::TryFromIntError;

fn widen_count(count: u16) -> u64 {
    u64::from(count)
}

fn record_count(items: &[String]) -> Result<u16, TryFromIntError> {
    u16::try_from(items.len())
}

fn exact_count(value: f64) -> Option<u32> {
    if !(0.0..=f64::from(u32::MAX)).contains(&value) || value.fract() != 0.0 {
        return None;
    }
    Some(value as u32)
}
```

`u32` has no `TryFrom<f64>` implementation. `exact_count` rejects non-finite values and out-of-range values with the range check, then rejects fractions. The remaining values fit exactly. Use a different rounding policy only when the domain calls for it.

## Exhaustiveness

A `_ =>` arm hides newly added enum variants from the compiler.

```rust
// Don't. Adding Status::Refunded silently prints "Done".
fn label(status: Status) -> &'static str {
    match status {
        Status::Pending => "Awaiting payment",
        _ => "Done",
    }
}
```

```rust
#[derive(Copy, Clone, Debug, PartialEq, Eq)]
enum Status {
    Pending,
    Paid,
    Shipped,
}

fn label(status: Status) -> &'static str {
    match status {
        Status::Pending => "Awaiting payment",
        Status::Paid => "Ready to ship",
        Status::Shipped => "On its way",
    }
}
```

Add `Status::Refunded` and the compiler flags `label`. A fallback is appropriate when the same behavior should apply to future variants. Foreign `#[non_exhaustive]` enums require one.

## Boundary parsing

Parse raw JSON, config, or wire payloads once at the boundary into domain types. `serde_json::Value` stops at that boundary.

```rust
use std::num::NonZeroU16;
use serde::Deserialize;

#[derive(Debug, Deserialize)]
#[serde(deny_unknown_fields)]
struct RawServerConfig {
    host: String,
    port: u16,
}

#[derive(Debug, Deserialize)]
#[serde(try_from = "RawServerConfig")]
struct ServerConfig {
    host: String,
    port: NonZeroU16,
}

impl TryFrom<RawServerConfig> for ServerConfig {
    type Error = &'static str;

    fn try_from(raw: RawServerConfig) -> Result<Self, Self::Error> {
        let host = raw.host.trim();
        if host.is_empty() {
            return Err("host must not be empty");
        }
        let port = NonZeroU16::new(raw.port).ok_or("port must be non-zero")?;
        Ok(Self {
            host: host.to_owned(),
            port,
        })
    }
}

fn parse_config(json: &str) -> Result<ServerConfig, serde_json::Error> {
    serde_json::from_str(json)
}
```

Reject unknown keys in closed config formats to catch typos. Allow extra fields in extensible wire formats. Here `try_from` ensures that `serde_json::from_str` validates the host and port.

## Schema-derived types

When a `.proto`, OpenAPI spec, SQL query, or shared wire crate already owns a struct, don't hand-copy a parallel struct that drifts. Pass the generated type or convert it at the boundary with `TryFrom`.

```rust
// Don't. Parallel summary struct drifts when wire::Order changes.
struct OrderSummary {
    id: String,
    status: String,
}
```

```rust
use std::fmt;

mod wire {
    pub struct Order {
        pub id: String,
        pub status: String,
        pub total_cents: u64,
    }
}

#[derive(Debug, Copy, Clone, PartialEq, Eq)]
enum OrderStatus {
    Pending,
    Paid,
}

#[derive(Debug, Clone, PartialEq, Eq)]
struct UnknownOrderStatus(String);

impl fmt::Display for UnknownOrderStatus {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        write!(f, "unknown order status: {:?}", self.0)
    }
}

impl std::error::Error for UnknownOrderStatus {}

struct Order {
    id: String,
    status: OrderStatus,
    total_cents: u64,
}

impl TryFrom<wire::Order> for Order {
    type Error = UnknownOrderStatus;

    fn try_from(raw: wire::Order) -> Result<Self, Self::Error> {
        let status = match raw.status.as_str() {
            "pending" => OrderStatus::Pending,
            "paid" => OrderStatus::Paid,
            _ => return Err(UnknownOrderStatus(raw.status)),
        };
        Ok(Self {
            id: raw.id,
            status,
            total_cents: raw.total_cents,
        })
    }
}

trait HasId {
    fn id(&self) -> &str;
}

impl HasId for Order {
    fn id(&self) -> &str {
        &self.id
    }
}

fn audit_key(item: &impl HasId) -> String {
    format!("audit:{}", item.id())
}
```

Convert wire types at the boundary with `TryFrom`. Use a small trait such as `HasId` only when a helper genuinely applies across unrelated types.

## Typed errors

Reuse a concrete error such as `io::Error` for a single failure source. Use an enum when callers handle failures differently. Applications and tests can use `anyhow` or `eyre` to add context.

```rust
// Don't. Callers can only match by parsing error strings, and errors get dropped.
fn load_port(raw: &str) -> Result<u16, String> {
    raw.parse::<u16>().map_err(|e| e.to_string())
}
```

```rust
use std::io;
use std::path::{Path, PathBuf};
use thiserror::Error;

#[derive(Debug, Error)]
pub enum ConfigError {
    #[error("failed to read config {path}")]
    Read {
        path: PathBuf,
        #[source]
        source: io::Error,
    },
    #[error("invalid port in {path}: {raw:?}")]
    InvalidPort { path: PathBuf, raw: String },
}

pub fn load_port(path: &Path) -> Result<u16, ConfigError> {
    let text = std::fs::read_to_string(path).map_err(|source| ConfigError::Read {
        path: path.to_path_buf(),
        source,
    })?;
    let trimmed = text.trim();
    trimmed.parse::<u16>().map_err(|_| ConfigError::InvalidPort {
        path: path.to_path_buf(),
        raw: trimmed.to_owned(),
    })
}
```

Preserve the original error when it explains the failure. Use the crate's existing error library or implement `Display` and `Error` directly.

## Borrow in signatures

Take a borrow when the function only reads its argument, so callers don't have to clone or give up ownership to call it.

```rust
// Don't. Takes ownership it only reads, so every caller clones to call it.
fn has_tag(needle: String, tags: Vec<String>) -> bool {
    tags.contains(&needle)
}
```

```rust
fn has_tag(needle: &str, tags: &[String]) -> bool {
    tags.iter().any(|t| t == needle)
}

fn joined_tags(tags: &[String]) -> String {
    tags.join(", ")
}
```

When a borrow error shows up, check whether the function only needs a borrow or whether reordering statements ends the previous borrow before reaching for `.clone()`.

## Same-type arguments

Rust has no keyword arguments. When positional parameters share a type, callers can swap them and still compile.

```rust
// Don't. transfer(target, source, amount) compiles and moves money the wrong way.
fn transfer(source: AccountId, target: AccountId, amount_cents: u64) {}
```

```rust
mod account {
    #[derive(Debug, Clone, PartialEq, Eq)]
    pub struct AccountId(String);

    #[derive(Debug, Clone, PartialEq, Eq)]
    pub struct EmptyAccountId;

    impl AccountId {
        pub fn parse(raw: &str) -> Result<Self, EmptyAccountId> {
            let trimmed = raw.trim();
            if trimmed.is_empty() {
                return Err(EmptyAccountId);
            }
            Ok(Self(trimmed.to_owned()))
        }

        pub fn as_str(&self) -> &str {
            &self.0
        }
    }
}

struct Transfer {
    source: account::AccountId,
    target: account::AccountId,
    amount_cents: u64,
}

fn execute_transfer(transfer: &Transfer) -> String {
    format!(
        "transfer {} from {} to {}",
        transfer.amount_cents,
        transfer.source.as_str(),
        transfer.target.as_str()
    )
}
```

Callers name the fields in `Transfer { source, target, amount_cents }`. This makes the roles visible. It still allows `source: target` because both fields hold `AccountId`. Use distinct types if the compiler must reject that swap.

## Closed sets

Use a named mode when a boolean at the call site hides what the caller selected.

```rust
// Don't. Call sites read compress(&bytes, true) with no clue what true means.
fn compress(data: &[u8], fast: bool) -> Vec<u8> {
    let _ = fast;
    data.to_vec()
}
```

```rust
use std::str::FromStr;

#[derive(Debug, Copy, Clone, PartialEq, Eq)]
enum Mode {
    Fast,
    Safe,
}

#[derive(Debug, PartialEq, Eq)]
struct ParseModeError(String);

impl FromStr for Mode {
    type Err = ParseModeError;

    fn from_str(raw: &str) -> Result<Self, Self::Err> {
        match raw.trim().to_ascii_lowercase().as_str() {
            "fast" => Ok(Self::Fast),
            "safe" => Ok(Self::Safe),
            _ => Err(ParseModeError(raw.to_owned())),
        }
    }
}

fn compress(data: &[u8], mode: Mode) -> Vec<u8> {
    match mode {
        Mode::Fast | Mode::Safe => data.to_vec(),
    }
}
```

Call sites read `compress(&bytes, Mode::Fast)`, and `FromStr` keeps text parsing next to the enum definition.

## `Path` for files

Accept `impl AsRef<Path>` when callers use different path types. Convert once and borrow `&Path` internally.

```rust
use std::io;
use std::path::Path;

pub fn load_config(path: impl AsRef<Path>) -> io::Result<String> {
    read_utf8(path.as_ref())
}

fn read_utf8(path: &Path) -> io::Result<String> {
    std::fs::read_to_string(path)
}
```

Public entry points accept `&str`, `String`, `&Path`, and `PathBuf`. Internal helpers stay monomorphic on `&Path` so they don't duplicate generated code for each caller type.

## Isolated `unsafe`

Keep `unsafe` out of business logic. When FFI or a measured hot path needs it, isolate the block in a small safe wrapper and state the exact invariant in a `// SAFETY:` comment.

```rust
use std::ffi::CString;
use std::os::raw::c_char;

unsafe extern "C" {
    fn strlen(s: *const c_char) -> usize;
}

pub fn c_byte_len(text: &str) -> Option<usize> {
    let c_text = CString::new(text).ok()?;
    // SAFETY: `CString::as_ptr` returns a valid, NUL-terminated pointer
    // that stays alive for the duration of this call.
    let len = unsafe { strlen(c_text.as_ptr()) };
    Some(len)
}
```

Every `unsafe` block must explain why the caller's preconditions make it sound right here, not just restate what the function does.

## Edition and clippy

Use modern control flow and inline format arguments. Scope any unavoidable lint suppression to the single item with a reason.

```rust
// Don't. Deeply nested matches and blanket crate-wide #[allow(clippy::all)].
fn host_port(raw: &str) -> Option<String> {
    match raw.split_once(':') {
        Some((host, port)) => match port.parse::<u16>() {
            Ok(p) => Some(format!("{}:{}", host, p)),
            Err(_) => None,
        },
        None => None,
    }
}
```

```rust
fn host_port(raw: &str) -> Option<String> {
    let (host, port_str) = raw.split_once(':')?;
    let Ok(port) = port_str.parse::<u16>() else {
        return None;
    };
    Some(format!("{host}:{port}"))
}

#[expect(
    clippy::cast_possible_truncation,
    reason = "clamped to 0..=255 before casting to u8"
)]
fn clamp_byte(value: u32) -> u8 {
    value.min(u32::from(u8::MAX)) as u8
}
```

`#[expect(...)]` warns if the lint stops firing later, so stale suppressions don't linger. On crates with `rust-version` older than 1.81, use `#[allow(...)]` with a comment.

## Real tests

Run the real code against real temporary files instead of introducing mock traits around simple I/O.

```rust
// Don't. A mock FileReader passes even when real path handling is broken.
trait FileReader {
    fn read(&self, path: &str) -> String;
}
```

```rust
use std::io;
use std::path::Path;

pub fn count_rows(path: &Path) -> io::Result<usize> {
    let content = std::fs::read_to_string(path)?;
    Ok(content.lines().filter(|line| !line.trim().is_empty()).count())
}

#[cfg(test)]
mod tests {
    use super::count_rows;

    #[test]
    fn skips_blank_lines() {
        let dir = tempfile::tempdir().expect("create temp dir");
        let file = dir.path().join("rows.csv");
        std::fs::write(&file, "a\n\nb\n").expect("write fixture");
        assert_eq!(count_rows(&file).expect("count rows"), 2);
    }
}
```

Fake only what can't run locally: network calls, paid APIs, clocks, and hardware.

## Structured telemetry

Log structured fields with the crate's existing logger, or `tracing` when it has none, so operators can filter by id or file name. Never log secrets or personal data.

```rust
// Don't. Unstructured stdout noise inside a library function.
fn import_rows_bad(count: usize) {
    println!("imported {count} rows");
}
```

```rust
use std::io;
use std::path::Path;

pub fn import_rows(path: &Path) -> io::Result<usize> {
    let content = std::fs::read_to_string(path)?;
    let mut imported = 0usize;
    for (index, line) in content.lines().enumerate() {
        if !line.contains(',') {
            tracing::warn!(
                line = index + 1,
                file = %path.display(),
                "skipped row without delimiter"
            );
            continue;
        }
        imported += 1;
    }
    tracing::info!(imported, file = %path.display(), "imported rows");
    Ok(imported)
}
```

Initialize the `tracing_subscriber` once in `main`, never inside library code. Reserve `println!` and `eprintln!` for CLI output.
