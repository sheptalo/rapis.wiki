Consider `GET /rooms/7/members?limit=2` with an `X-Client` header. The path identifies the room, the query limits the result, and the header describes the caller. Each value enters the handler differently.

## Match a path parameter by name

A route containing `{room_id}` supplies the argument `room_id` automatically. Annotate it with `int` to receive `7` as a number. The original string `"7"` stays available in `request.path_params["room_id"]`.

## Enable query parsing

Set a default on the router to read query arguments on its routes and descendants. The [quick start](https://github.com/sheptalo/rapis/wiki/Getting-started) already includes this line.

```python
from rapis import MsgSpecParser

router.parser = MsgSpecParser()
```

Now `limit: int = 10` receives `2` for `?limit=2` and `10` when the key is absent. Invalid input such as `?limit=two` produces `400` before the handler runs. A Python default alone supplies a fallback. It does not read the URL.

## Access headers and raw values

Annotate any parameter with `Request` to receive the current request. The name is up to you. For example, `req: Request` gives you access to the following attributes.

| Attribute | Contents |
| --- | --- |
| `req.scope` | Server metadata including `method`, `path`, `headers` and the raw `query_string` |
| `req.path_params` | Matched path parameters as strings |
| `req.query` | A string dictionary parsed on first access. For repeated keys the last value wins |
| `req.state` | A fresh dictionary for values shared with [middleware](https://github.com/sheptalo/rapis/wiki/Middleware) |
| `req.body` | Bytes populated before argument binding when an active parser needs the body |
| `req.proto` | Granian's HTTP protocol object. In a handler without a body parser, `await req.proto()` reads the body |

If a parser has already read the request body, use `req.body` to access those bytes.

## Putting it together

With the query parser above, add this route to the same router.

```python
from rapis import Request


@router.get("/rooms/{room_id}/members")
async def members(req: Request, room_id: int, limit: int = 10) -> dict:
    return {
        "room": room_id,
        "raw_room": req.path_params["room_id"],
        "limit": limit,
        "client": req.scope.headers.get("x-client", "unknown"),
    }
```

```bash
curl -sS -H 'X-Client: lobby' 'http://127.0.0.1:8000/rooms/7/members?limit=2'
```

```json
{"room":7,"raw_room":"7","limit":2,"client":"lobby"}
```

## What if two sources use the same name?

Rapis chooses a source for each argument when it builds the route. The first matching rule wins. For example, `?room_id=99` cannot change the room selected by `/rooms/7/members`.

| Order | Match | Source |
| --- | --- | --- |
| 1 | Annotated with `Request` | The current request |
| 2 | Name appears in the path template | Converted path value |
| 3 | Name appears in inner middleware's `provides` | The corresponding entry in `request.state` |
| 4 | Name appears in a parser's `fields` | That parser |
| 5 | A parser has `fields=None` | The parser for remaining arguments |
| 6 | No source claimed the argument | Python default, or `BuildError` if required |

On a route with its own parser decorators, those decorators replace the inherited parser. See [JSON and validation](https://github.com/sheptalo/rapis/wiki/JSON-and-validation) to keep a query parameter alongside a body parser.
