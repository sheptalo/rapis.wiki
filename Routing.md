A router groups endpoints under a shared prefix. You can define the entire group in its own module and attach it to the application in one place.

## Give the group a prefix

Create a router for rooms. Paths in its decorators are relative to `/rooms`.

```python
from rapis import Router

rooms = Router(prefix="/rooms")


@rooms.get("")
async def list_rooms() -> list[int]:
    return [7, 42]
```

An empty path points to the prefix itself. Use `@rooms.get("/")` if you want to match a trailing slash. Rapis joins the strings exactly as written.

## Add a path parameter

A placeholder captures a nonempty string up to the next slash. Give the handler a parameter with the same name. The annotation controls conversion after the route matches.

```python
@rooms.get("/{room_id}")
async def room_by_id(room_id: int) -> dict:
    return {"id": room_id}


@rooms.get("/featured")
async def featured() -> dict:
    return {"id": 42}
```

Rapis tries literal paths first, so `/featured` reaches `featured` even though the parameterized route appears first. A value like `/abc` reaches the integer conversion and produces `400`.

## Share a handler across methods

Use `get`, `post`, `put`, `patch` or `delete` for a single method. Each takes a path and an optional `status`. Use `route` when multiple methods share one operation.

```python
@rooms.route("/{room_id}", methods=["PUT", "PATCH"], status=202)
async def schedule_update(room_id: int) -> dict:
    return {"queued": room_id}
```

Omitting `methods` on `route` creates a wildcard for methods without an explicit match. Register each method once per full path.

## Putting it together

The three blocks above define one reusable `rooms` router. Attach it to your existing root `router` through a parent with an API prefix.

```python
api = Router(prefix="/api")
api.include_router(rooms)
router.include_router(api)
```

With an empty root prefix, `"/api" + "/rooms" + "/{room_id}"` becomes `/api/rooms/{room_id}`. If a parent prefix contains a placeholder, every child handler on that path must accept it too.

| Request | Result |
| --- | --- |
| `GET /api/rooms` | `200` · `[7,42]` |
| `GET /api/rooms/featured` | `200` · `{"id":42}` |
| `PATCH /api/rooms/7` | `202` · `{"queued":7}` |
| `DELETE /api/rooms/7` | `405` with `Allow: GET, PATCH, PUT` |
| `GET /api/rooms/` | `404` because the collection uses an empty decorator path |

The nearest router setting supplies the default `parser` and `serializer`. A decorator on the handler overrides the corresponding default. Parent [middleware](https://github.com/sheptalo/rapis/wiki/Middleware) wraps the child middleware. Use [`app.build()`](https://github.com/sheptalo/rapis/wiki/Troubleshooting) to catch duplicate registrations and missing arguments before serving requests.
