Build a single endpoint that returns a room ID and an optional member list. You need Python 3.12 or newer and two terminals.

## Install Rapis

In an empty directory, create a virtual environment. The commands below use a POSIX shell.

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install 'rapis[standard]==0.2.0'
```

The `standard` extra installs Granian. For file uploads, install [the multipart extra](https://github.com/sheptalo/rapis/wiki/Multipart-uploads) as well.

## Create the app

Save this as `main.py`.

```python
from rapis import App, MsgSpecParser, Router

router = Router()
router.parser = MsgSpecParser()


@router.get("/rooms/{room_id}")
async def get_room(room_id: int, include_members: bool = False) -> dict:
    room: dict[str, object] = {"id": room_id}
    if include_members:
        room["members"] = ["pilot"]
    return room


app = App(router)
```

The router matches the path. `MsgSpecParser()` reads query parameters. The handler builds a sample response for any integer ID. To store rooms and look them up later, see the [lobby example](https://github.com/sheptalo/rapis/wiki/Examples).

## Start Granian

Run this in the directory containing `main.py`.

```bash
granian main:app
```

`main` names the Python module and `app` names the object inside it. Granian builds the routes at startup. Keep this terminal open.

## Send three requests

In the second terminal, ask for a room with its members.

```bash
curl -sS 'http://127.0.0.1:8000/rooms/42?include_members=true'
```

```json
{"id":42,"members":["pilot"]}
```

Rapis converts the path segment `42` to an integer and the query value `true` to a boolean. The handler receives `room_id=42` and `include_members=True`.

Omit the flag to use its Python default, `False`.

```bash
curl -sS http://127.0.0.1:8000/rooms/42
```

```json
{"id":42}
```

Finally, pass a value that cannot be converted to an integer.

```bash
curl -i http://127.0.0.1:8000/rooms/abc
```

The path matches, but validation fails before the handler runs. Expect `400 Bad Request` and a JSON object with a `detail` field. With msgspec 0.23.0 the response looks like this.

```json
{"detail":"Expected `int`, got `str` - at `$.room_id`"}
```

The field path `$.room_id` identifies the argument that failed conversion. A path such as `/unknown` gives `404` instead.

## Add a component

Keep this `main.py` as a starting point. The guides use the existing `router`. Add the definitions and registrations above `app = App(router)`. If a guide configures `App` itself, replace that last line. Stop Granian with **Ctrl+C** and run `granian main:app` again after editing.

For example, [add a request ID](https://github.com/sheptalo/rapis/wiki/Middleware) to the router. Then repeat the first request with `curl -i` to see the new response header.

Continue with [Routing](https://github.com/sheptalo/rapis/wiki/Routing) or [accept a JSON body](https://github.com/sheptalo/rapis/wiki/JSON-and-validation). If startup fails, use the [build check](https://github.com/sheptalo/rapis/wiki/Troubleshooting).
