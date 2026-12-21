If Granian fails during startup, check how Rapis builds the routes. If the server starts, look for the response's `detail` field or the last exception in the server log.

## The server will not start

Run these commands in the same environment and directory as Granian. Adjust the import if your app lives outside `main.py`.

```bash
python -c 'from importlib.metadata import version; print(version("rapis"))'
python -c 'from main import app; app.build()'
```

The first command prints the installed version. The second imports the app and compiles the routes without opening a socket. If the import fails, check the module and object names in `granian main:app`. For a `BuildError`, look for the handler name and the message fragments below. The multipart dependency check raises `RuntimeError`.

| Message fragment | What to check |
| --- | --- |
| `parameter 'limit'` … `(path, middleware.provides, parser or default)` | A type annotation alone supplies no value. For a query argument, set `router.parser = MsgSpecParser()` on the router that owns the route |
| `not allowed ['id']` | The full route contains `{id}`. Give the handler an argument named `id`, or rename the placeholder to match. Check parent prefixes too |
| `path params repeated` | A parent prefix and a child path may both use `{id}`. Give each value a distinct name |
| `Only one parser can take the remaining parameters` | Give all but one parser explicit `fields`. A one-element tuple needs a comma, as in `fields=("dry_run",)` |
| `unknown parser fields` | A name in `fields` is missing from the handler. Check whether a parser inherited from a parent applies to more routes than intended |
| `ambiguous handlers for GET` | Check the joined paths, methods and calls to `include_router`. Including the same router twice registers its handlers twice |
| `outer middlewares allowed only in root router` | Move dispatch-wide middleware to the router passed to `App`. For a subtree, use `middlewares` |
| `MultipartParser requires the rapis[multipart] extra` | Install the [multipart extra](https://github.com/sheptalo/rapis/wiki/Multipart-uploads) in the server environment. If installed, check for a conflicting `multipart` package using the command below |

For the multipart error, inspect the imported module and check whether it exposes the parser Rapis uses. The second value should be `True`.

```bash
python -c 'import multipart; print(multipart.__file__, hasattr(multipart, "PushMultipartParser"))'
```

## A query flag breaks JSON decoding

**Symptom.** A POST used to accept `{"name":"Ada"}`. After adding `dry_run: bool = False`, the same request returns `400` with `Object missing required field` for `data`. Wrapping the payload in `{"data":{"name":"Ada"}}` makes the request succeed, but `?dry_run=true` still has no effect.

**Cause.** The handler used to have just one body argument, `data: Payload`, where `Payload` is a `msgspec.Struct`. The body parser now owns both arguments. It looks for the keys `data` and `dry_run` inside the JSON object. A parser decorator also replaces the router's default query parser.

**Fix.** Assign the flag to the query parser on this route. The body parser gets a single struct again. Here `Payload` is the existing struct with a `name: str` field.

```python
@router.post("/users")
@MsgSpecParser("query", fields=("dry_run",))
@MsgSpecParser("body")
async def create(data: Payload, dry_run: bool = False) -> dict:
    return {"name": data.name, "dry_run": dry_run}
```

Retry `POST /users?dry_run=true` with the original flat JSON. The handler should receive `dry_run=True`. See [JSON and validation](https://github.com/sheptalo/rapis/wiki/JSON-and-validation).

## The log shows `KeyError` for a middleware argument

**Symptom.** The app builds, but some requests fail with `500` and `KeyError: 'request_id'` before the route handler runs.

**Check the traceback.** If it points to `state[n]` in `rapis/_build.py`, Rapis has already selected middleware as the source for that argument. A handler default such as `request_id: str = "fallback"` cannot fill a missing dictionary key.

**Fix.** Check every branch that calls `await handler(request)`. Set `request.state["request_id"]` on each one, including the branch where an incoming header is absent. If the value is genuinely optional, store `None` and accept `str | None`, or read `request.state.get("request_id")` directly. See [Middleware](https://github.com/sheptalo/rapis/wiki/Middleware).

## Invalid input produces 500 instead of 400

If the log contains `ValueError: invalid literal for int()`, look for manual conversion such as `int(request.query["limit"])`. By default Rapis maps `msgspec.ValidationError` to `400`. A plain `ValueError` reaches the unhandled exception path.

Let [`MsgSpecParser`](https://github.com/sheptalo/rapis/wiki/Request-parameters) convert a typed query argument.

```python
@router.get("/items")
@MsgSpecParser("query")
async def items(limit: int) -> dict:
    return {"limit": limit}
```

Retry with `?limit=x`. The client should receive `400` with a detail pointing to `$.limit`. For custom input formats, catch the specific conversion error where you parse the value and raise `HTTPError(400, "Invalid limit")`.

## CORS headers disappear only on rejected requests

Send the same `Origin` header to a successful route and to the failing request. Compare `Access-Control-Allow-Origin`. If both responses lack the header, check the allowed origins and register `CORSMiddleware` first on `root.outer_middlewares`.

If only the rejection lacks the header, inspect the next **outer** middleware. When it raises `HTTPError`, the exception passes back through CORS before Rapis converts it to a response. Return a response directly from that rejection branch so CORS can add its headers. Import `json_response` from `rapis`.

```python
return json_response({"detail": "Forbidden"}, status=403)
```

An `HTTPError` raised inside a route handler is mapped earlier, inside dispatch. The same outer CORS middleware can add headers to that response. See [Middleware](https://github.com/sheptalo/rapis/wiki/Middleware).

## A small upload returns 413

Check the JSON `detail` before changing [upload limits](https://github.com/sheptalo/rapis/wiki/Multipart-uploads).

| Detail | What counts | What to change |
| --- | --- | --- |
| `Request body too large` | The entire encoded body, including boundaries, headers and text fields | Compare the total size with `max_body_size`. A file exactly at the limit leaves no room for form overhead |
| `Multipart form limit exceeded` | The multipart parser hit a limit. Even fields the handler ignores count toward `max_parts` | Count every part, including repeated names and extra fields sent by the client |

If the response has neither detail, check whether the request reached Granian before changing the parser configuration.
