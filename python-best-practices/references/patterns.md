# Python patterns

Python 3.13 / strict Pyright. See [type-system-discipline](../../principles/type-system-discipline.md) and [boundary-discipline](../../principles/boundary-discipline.md).

## Discriminated unions & exhaustiveness

```python
from dataclasses import dataclass
from typing import assert_never

@dataclass(frozen=True)
class Loading: pass

@dataclass(frozen=True)
class Ready: diff: str

@dataclass(frozen=True)
class Failed: error: str

type DiffState = Loading | Ready | Failed

def render(state: DiffState) -> str:
    match state:
        case Loading(): return "Loading..."
        case Ready(diff=diff): return diff
        case Failed(error=error): return f"Error: {error}"
        case _: assert_never(state)
```

Also end `StrEnum`/`Literal` matches with `case _: assert_never(x)` (mypy/basic pyright otherwise fall through silently).

## Branded types & constructive totals

```python
from collections.abc import Sequence
from datetime import timedelta
from typing import NewType
from uuid import UUID

AgentId = NewType("AgentId", str)
Duration = NewType("Duration", timedelta)
type NonEmpty[T] = tuple[T, *tuple[T, ...]]

def parse_agent_id(raw: str) -> AgentId:
    return AgentId(str(UUID(raw)))

def parse_duration(value: timedelta) -> Duration:
    if value < timedelta(0):
        raise ValueError(f"negative duration: {value}")
    return Duration(value)

def first_price(prices: NonEmpty[int]) -> int: return prices[0]
def maybe_first(prices: Sequence[int]) -> int | None: return prices[0] if prices else None
```

Keep `AgentId(...)` inside its parser (`isinstance(x, AgentId)` raises `TypeError`). Guard `datetime + Duration` against `OverflowError`.

## Boundary parsing & no unchecked casts

```python
import json
from enum import StrEnum
from pydantic import BaseModel, ConfigDict

class Status(StrEnum):
    PENDING = "pending"
    PAID = "paid"

class Order(BaseModel):
    model_config = ConfigDict(frozen=True, strict=True, extra="forbid")
    id: str
    status: Status
    quantity: int

order = Order.model_validate_json('{"id":"A1","status":"paid","quantity":2}')
```

Use `extra="ignore"` for evolving wire formats and `model_validate_json` for raw JSON (strict mode rejects `true` for `int` or `"2"` for `int`). For flat untyped dicts, annotate `json.loads(...)` as `object` and exclude `bool` manually:

```python
def parse_order(raw: str) -> tuple[str, int]:
    payload: object = json.loads(raw)
    match payload:
        case {"id": str(order_id), "quantity": int(qty)} if not isinstance(qty, bool):
            return order_id, qty
        case _:
            raise ValueError("invalid order")
```

Scope stub workarounds: `# type: ignore[no-untyped-call]`.

## Type guards

```python
from typing import TypeGuard, TypeIs

def is_text_pair(pair: tuple[str, str] | tuple[int, int]) -> TypeIs[tuple[str, str]]:
    return isinstance(pair[0], str)

def is_json_int(value: object) -> TypeGuard[int]:
    return isinstance(value, int) and not isinstance(value, bool)
```

Use `TypeGuard` for `is_json_int`: `TypeIs[int]` would let checkers treat rejected `True` as the other union branch.

## Keyword-only args, `Path`, and schema reuse

```python
import logging, os
from collections.abc import Callable
from decimal import Decimal
from functools import wraps
from pathlib import Path
from typing import Protocol, TypedDict, Unpack

def transfer(*, source: AgentId, target: AgentId, amount: Decimal) -> None: ...
def load_config(path: str | os.PathLike[str]) -> str: return Path(path).read_text(encoding="utf-8")

class HasId(Protocol):
    @property
    def id(self) -> str: ...

class RetryOpts(TypedDict, total=False):
    attempts: int
    backoff: float

def fetch(url: str, **opts: Unpack[RetryOpts]) -> str: ...

def logged[**P, R](fn: Callable[P, R]) -> Callable[P, R]:
    log = logging.getLogger(__name__)
    @wraps(fn)
    def wrap(*args: P.args, **kwargs: P.kwargs) -> R:
        log.debug("calling %s", getattr(fn, "__name__", repr(fn)))
        return fn(*args, **kwargs)
    return wrap
```

Pass owning models instead of parallel DTO classes; take `Path` internally.

## Tests & structured logging

```python
import logging
from pathlib import Path

log = logging.getLogger(__name__)

def count_rows(path: Path) -> int:
    return sum(1 for line in path.read_text("utf-8").splitlines() if line.strip())

def test_count_rows(tmp_path: Path) -> None:
    p = tmp_path / "rows.csv"
    p.write_text("a\n\nb\n", encoding="utf-8")
    assert count_rows(p) == 2

log.info("imported rows", extra={"source_file": "rows.csv", "imported": 2})
```

Fake only network, paid APIs, clocks, and hardware. Configure formatters at entry; avoid reserved `LogRecord` keys.
