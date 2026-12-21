`MsgSpecParser("body")` can bind JSON keys to individual arguments or decode an entire document into a `msgspec.Struct`. The choice depends on the arguments assigned to the body parser.

## Bind individual keys

For a flat object, use one argument per key on an existing `router`.

```python
from rapis import MsgSpecParser


@router.post("/rename")
@MsgSpecParser("body")
async def rename(room_id: int, name: str) -> dict:
    return {"id": room_id, "name": name}
```

```bash
curl -sS http://127.0.0.1:8000/rename \
  -H 'Content-Type: application/json' \
  -d '{"room_id":7,"name":"Sunrise"}'
```

```json
{"id":7,"name":"Sunrise"}
```

## Define a reusable body schema

For constraints and defaults, describe the document with a struct. A group needs a nonempty name, allows one to eight people and defaults to one person.

```python
from typing import Annotated

from msgspec import Meta, Struct


class Group(Struct, forbid_unknown_fields=True):
    name: Annotated[str, Meta(min_length=1)]
    size: Annotated[int, Meta(ge=1, le=8)] = 1
```

When `group: Group` is the only argument assigned to the body parser, send `{"name":"Night Shift","size":3}` directly. A `group` wrapper would introduce an unknown field.

## Keep a flag in the query string

Suppose a route also accepts `verbose: bool = False`. A route parser replaces the router's default parser. Give the flag its own query parser and leave the struct to the body parser.

```python
query_options = MsgSpecParser("query", fields=("verbose",))
body = MsgSpecParser("body")
```

`fields` names the handler arguments a parser should claim. Only one parser on the route may leave `fields` unset to collect the remaining arguments. The path supplies `room_id` before either parser runs.

## Putting it together

Use the two parser instances as decorators. The handler can now decide whether the group fits into four available seats.

```python
@router.post("/rooms/{room_id}/preview")
@query_options
@body
async def preview(room_id: int, group: Group, verbose: bool = False) -> dict:
    result: dict[str, object] = {"room": room_id, "fits": group.size <= 4}
    if verbose:
        result["requested"] = group.size
    return result
```

```bash
curl -sS 'http://127.0.0.1:8000/rooms/7/preview?verbose=true' \
  -H 'Content-Type: application/json' \
  -d '{"name":"Night Shift","size":3}'
```

```json
{"room":7,"fits":true,"requested":3}
```

| Change to the request | Result |
| --- | --- |
| Omit `size` | The struct supplies `1` |
| Set `size` to `5` | The document passes validation. The handler returns `200` with `"fits":false` |
| Set `size` to `0` | The schema rejects the document with `400`. The error points to `$.size` |
| Omit `?verbose=true` | The handler uses `False` and leaves `requested` out of the response |

If adding a query argument suddenly makes a valid body fail, check [which arguments the body parser owns](https://github.com/sheptalo/rapis/wiki/Troubleshooting).
