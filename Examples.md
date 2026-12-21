The [examples directory](https://github.com/sheptalo/rapis/tree/0.2.0/examples) contains two complete applications. Run the lobby to explore request handling or the Dishka example to trace the lifetime of a dependency. For a single-file app, start with [Getting started](https://github.com/sheptalo/rapis/wiki/Getting-started).

## Set up the examples

Clone the matching release and use the same Python environment for both examples. These commands use a POSIX shell and Python 3.12+.

```bash
git clone --branch 0.2.0 --depth 1 https://github.com/sheptalo/rapis.git
cd rapis
python3 -m venv .venv
source .venv/bin/activate
python -m pip install '.[standard]'
```

Run each server from the repository root. Stop it with **Ctrl+C** before starting the next one.

## Game lobby

[Read the lobby code](https://github.com/sheptalo/rapis/blob/0.2.0/examples/lobby/main.py). This app stores rooms in memory. Use one worker so every request sees the same rooms. Restarting clears them.

```bash
granian examples.lobby.main:app
```

In a second terminal, create the first room on a fresh server.

```bash
curl -sS http://127.0.0.1:8000/rooms \
  -H 'Content-Type: application/json' \
  -d '{"name":"Night Shift","host":"pilot"}'
```

The server returns `201`. The model supplies the default capacity of four.

```json
{"id":1,"name":"Night Shift","capacity":4,"members":["pilot"]}
```

Read it twice. If you have already created rooms, substitute the ID from the previous response.

```bash
curl -sS http://127.0.0.1:8000/rooms/1
curl -sS 'http://127.0.0.1:8000/rooms/1?include_members=true'
```

Both requests return `200`. The first omits `members` entirely. The second includes the host in the list. The `Room` struct uses `omit_defaults=True`, so a field set to its default value of `None` is left out of the JSON.

Try two failures.

```bash
curl -i http://127.0.0.1:8000/rooms \
  -H 'Content-Type: application/json' \
  -d '{"name":"Quiet","host":"pilot","capacity":1}'
curl -i http://127.0.0.1:8000/rooms/9999
```

The first fails [validation](https://github.com/sheptalo/rapis/wiki/JSON-and-validation) with `400` because capacity must be between 2 and 16. The second reaches the handler, which raises [`HTTPError`](https://github.com/sheptalo/rapis/wiki/Responses-and-errors). Rapis sends `404` for the unknown room.

## Dependency injection with Dishka

Stop the lobby server. In the first terminal, with the same virtual environment active, install Dishka and run the second example.

```bash
python -m pip install 'dishka==1.10.1'
granian examples.dishka_integration.main:app
```

Send two requests from the second terminal.

```bash
curl -sS -w '\n' http://127.0.0.1:8000/
curl -sS -w '\n' http://127.0.0.1:8000/
```

Compare the `something` values. With one worker both requests return the same number because the provider creates one object per application container. The number can change after a restart.

1. [The provider](https://github.com/sheptalo/rapis/blob/0.2.0/examples/dishka_integration/main.py) declares `Something` with `Scope.APP`.
2. [The middleware](https://github.com/sheptalo/rapis/blob/0.2.0/examples/dishka_integration/integration.py) opens a child container for the request, saves it in `request.state["container"]` and closes it when the handler finishes.
3. The example's `@inject` wrapper receives a `Request` from Rapis and resolves `FromDishka` arguments using that child container.

The route in `examples/dishka_integration/main.py` shows the order of the decorators.

```python
@router.get("/")
@inject
async def index(something: FromDishka[Something]) -> dict:
    return {"something": id(something)}
```

Keep `@inject` immediately above the handler function so `@router.get` registers the wrapper. Both `inject` and `DishkaMiddleware` live in the example. For a simpler way to supply a value, see [Middleware](https://github.com/sheptalo/rapis/wiki/Middleware).
