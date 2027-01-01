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

End `StrEnum`/`Literal` matches with `case _: assert_never(x)` too (mypy/basic pyright otherwise fall through).

## Branded types & constructive totals

```python
from collections.abc import Sequence
from datetime import timedelta
from typing import NewType
from uuid import UUID

AgentId = NewType("AgentId", str)
Duration = NewType("Duration", timedelta)
type NonEmpty[T] = tuple[T, *tuple[T, ...]]
def parse_agent_id(raw: str) -> AgentId: return AgentId(str(UUID(raw)))
def parse_duration(v: timedelta) -> Duration:
    if v < timedelta(0): raise ValueError(f"negative duration: {v}")
    return Duration(v)
def first_price(prices: NonEmpty[int]) -> int: return prices[0]
def maybe_first(prices: Sequence[int]) -> int | None: return prices[0] if prices else None
```

Keep `AgentId(...)` inside its parser (`isinstance(x, AgentId)` raises `TypeError`). Guard `datetime + Duration` against `OverflowError`.

## Boundary parsing, casts & type guards

```python
import json
from enum import StrEnum
from typing import TypeGuard, TypeIs
from pydantic import BaseModel, ConfigDict

class Status(StrEnum): PENDING = "pending"; PAID = "paid"
class Order(BaseModel):
    model_config = ConfigDict(frozen=True, strict=True, extra="forbid")
    id: str; status: Status; quantity: int
order = Order.model_validate_json('{"id":"A1","status":"paid","quantity":2}')
def parse_order(raw: str) -> tuple[str, int]:
    match json.loads(raw):
        case {"id": str(oid), "quantity": int(qty)} if not isinstance(qty, bool): return oid, qty
        case _: raise ValueError("invalid order")
def is_text_pair(p: tuple[str, str] | tuple[int, int]) -> TypeIs[tuple[str, str]]: return isinstance(p[0], str)
def is_json_int(v: object) -> TypeGuard[int]: return isinstance(v, int) and not isinstance(v, bool)
```

Use `extra="ignore"` for evolving wire formats, `model_validate_json` for raw JSON (strict rejects `true`/`"2"` for `int`), and `TypeGuard` for `is_json_int` (`TypeIs[int]` misclassifies rejected `True`). Scope stubs: `# type: ignore[no-untyped-call]`.

## Keyword-only args, `Path`, tests & structured logging

```python
import logging, os
from collections.abc import Callable
from decimal import Decimal
from functools import wraps
from pathlib import Path
from typing import Protocol, TypedDict, Unpack

def transfer(*, source: AgentId, target: AgentId, amount: Decimal) -> None: ...
def load_config(path: str | os.PathLike[str]) -> str: return Path(path).read_text(encoding="utf-8")
class HasId(Protocol): id: str
class RetryOpts(TypedDict, total=False): attempts: int; backoff: float
def fetch(url: str, **opts: Unpack[RetryOpts]) -> str: ...
def logged[**P, R](fn: Callable[P, R]) -> Callable[P, R]:
    log = logging.getLogger(__name__)
    @wraps(fn)
    def wrap(*args: P.args, **kwargs: P.kwargs) -> R:
        log.debug("calling %s", getattr(fn, "__name__", repr(fn))); return fn(*args, **kwargs)
    return wrap
def count_rows(path: Path) -> int: return sum(1 for l in path.read_text("utf-8").splitlines() if l.strip())
def test_count_rows(tmp_path: Path) -> None:
    p = tmp_path / "rows.csv"; p.write_text("a\n\nb\n", encoding="utf-8")
    assert count_rows(p) == 2
```

Pass owning models instead of parallel DTOs; take `Path` internally. Fake only network, paid APIs, clocks, and hardware. Emit structured logs (`log.info("imported", extra={"file": "rows.csv", "imported": 2})`), configure formatters at entry, and avoid reserved `LogRecord` keys.
