A middleware wraps the next handler. For example, you can generate one request ID, pass it to the route as a normal argument and put the same ID in a response header.

## Wrap the next handler

Rapis calls middleware with two arguments. `request` holds the current HTTP exchange. `handler` is the next callable in the chain. A middleware that simply passes the request through looks like this.

```python
from rapis import Handler, Request, Response


class PassThrough:
    async def __call__(self, handler: Handler, request: Request) -> Response:
        response = await handler(request)
        return response
```

Code before `await handler(request)` prepares the request. Code after it can change the returned `Response`. To stop the chain early, return a response without calling `handler`.

## Declare an argument with `provides`

Add this class attribute to tell Rapis which handler argument the middleware supplies.

```python
provides = ("request_id",)
```

When Rapis builds the route, it sees the name `request_id` in `provides` and prepares to look it up in request state. A handler can now declare `request_id: str`. The declaration tells Rapis **where to look**. The middleware still has to write the value.

## Store the value in `request.state`

Each request gets a fresh dictionary. Use `uuid4` from Python's `uuid` module to generate an ID. Inside `__call__`, store it before calling the next handler.

```python
request_id = uuid4().hex
request.state["request_id"] = request_id
response = await handler(request)
response.headers.append(("x-request-id", request_id))
return response
```

The entry must exist when the handler runs. The names in `provides`, `request.state` and the handler signature must agree. Rapis passes the stored object directly, so the middleware is responsible for its type.

You can also share data through `request.state` without declaring `provides`. In that case, accept a `Request` in the handler and read the dictionary yourself. This is useful for optional metadata.

## Choose where to register it

Use the [router from Getting started](https://github.com/sheptalo/rapis/wiki/Getting-started) or another existing router. Register the middleware before the app builds its routes.

| Registration | Scope |
| --- | --- |
| `router.middlewares.append(RequestID())` | Matched routes on this router and its children. Use this list for `provides` |
| `root.outer_middlewares.append(...)` | Runs before route matching, including preflight, 404 and 405 responses. Only the root accepts this list |

To limit the ID to one group, call `api.middlewares.append(RequestID())` on a child router and attach it with `router.include_router(api)`.

The first item in a list receives the request first and sees the response last. For a matched child route, parent middleware wraps child middleware.

## Putting it together

The block below combines the steps above. Add it once, before `app = App(router)`. The route only needs the ID, so it can leave request and header handling to the middleware.

```python
from uuid import uuid4

from rapis import Handler, Request, Response


class RequestID:
    provides = ("request_id",)

    async def __call__(self, handler: Handler, request: Request) -> Response:
        request_id = uuid4().hex
        request.state["request_id"] = request_id
        response = await handler(request)
        response.headers.append(("x-request-id", request_id))
        return response


router.middlewares.append(RequestID())


@router.get("/status")
async def status(request_id: str) -> dict:
    return {"request_id": request_id}
```

```bash
curl -i http://127.0.0.1:8000/status
```

Compare the `x-request-id` header with the `request_id` field in the JSON body. They should match. Send a second request and both should carry a new ID.

## Built-in middleware

### CORS

For browser preflight requests, register CORS on the root router before any middleware that may reject a request. Here `router` is the root passed to `App`.

```python
from rapis import CORSMiddleware

router.outer_middlewares.append(
    CORSMiddleware(allow_origins=["https://example.com"])
)
```

```bash
curl -i -X OPTIONS http://127.0.0.1:8000/status \
  -H 'Origin: https://example.com' \
  -H 'Access-Control-Request-Method: GET'
```

Expect `204` and `Access-Control-Allow-Origin: https://example.com`. The preflight finishes before `RequestID` runs. If only error responses lose CORS headers, see [Troubleshooting](https://github.com/sheptalo/rapis/wiki/Troubleshooting).

### Gzip

To compress eligible responses on a router and its children, add the following middleware.

```python
from rapis import GZipMiddleware

router.middlewares.append(GZipMiddleware())
```

The defaults are `minimum_size=1000` bytes and `compresslevel=5`. The short response from `/status` stays uncompressed. For a larger response, send `Accept-Encoding: gzip` and check for `Content-Encoding: gzip`. Eligible responses include `Vary: Accept-Encoding` even when the client declines compression.

Gzip skips empty, already encoded and partial responses, event streams and responses marked `no-transform`. See [Examples](https://github.com/sheptalo/rapis/wiki/Examples) for another use of middleware, managing a Dishka container per request.
