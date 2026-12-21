The default serializer uses the handler's return annotation to decide what to send. A plain dictionary is enough for JSON. Reach for `Response` when you need control over headers or raw bytes.

## Set a status and choose a body

Use the status on the route decorator when every successful request has the same outcome. For an empty response, annotate the handler with `-> None`.

```python
@router.post("/jobs", status=202)
async def schedule() -> dict:
    return {"queued": True}


@router.post("/heartbeat")
async def heartbeat() -> None:
    pass
```

`POST /jobs` returns `202` with `{"queued":true}`. The heartbeat returns `204` with an empty body. With `-> None`, the default status `200` becomes `204` and any other configured status stays in place. The serializer discards a return value under that annotation.

## Set headers or send bytes

Use `json_response` to encode a mapping and add headers. For plain text, construct a `Response` with a list of header pairs and a bytes body. In both cases, `-> Response` tells Rapis to pass the result through unchanged.

```python
from rapis import HTTPError, Response, json_response


@router.get("/jobs/{job_id}")
async def job(job_id: int) -> Response:
    if job_id != 7:
        raise HTTPError(404, "Job not found")
    return json_response({"id": job_id}, headers=[("cache-control", "no-store")])


@router.get("/health")
async def health() -> Response:
    return Response(200, [("content-type", "text/plain")], b"ok")
```

A handler with no return annotation or with `-> Any` also passes through a `Response` and encodes other values as JSON. See [custom serializers](https://github.com/sheptalo/rapis/wiki/Custom-parsers-and-serializers) to change a whole router's output format.

## Decide where to handle a failure

Use `HTTPError` in an endpoint that already knows the status and message. A shared application exception can stay independent of HTTP. Map it to a response in one place.

```python
from rapis import Request


class QueueFull(Exception):
    pass


def queue_full(exc: QueueFull, request: Request) -> Response:
    body = {"detail": str(exc), "path": request.scope.path}
    return json_response(body, status=409)
```

Exception handlers are **synchronous**. Rapis checks the exception class first, then its base classes in method resolution order. Registering a handler for an existing type replaces its default mapping.

| Exception | Default response |
| --- | --- |
| `HTTPError(status, detail)` | Supplied status and a JSON `detail` |
| `msgspec.ValidationError` | `400` with validation details |
| Other `msgspec.DecodeError` | `400` with `{"detail":"JSON Decode Error"}` |
| Unmapped exception | Rapis logs the exception and sends `500` with `Internal Server Error` |

## Putting it together

Here the retry route raises `QueueFull` to exercise the error path. Replace the existing `app = App(router)` line with the registration below, after the route definitions.

```python
from rapis import App


@router.post("/jobs/retry")
async def retry() -> None:
    raise QueueFull("Try again later")


app = App(router, exception_handlers={QueueFull: queue_full})
```

```bash
curl -i http://127.0.0.1:8000/jobs/99
curl -i -X POST http://127.0.0.1:8000/jobs/retry
```

The first request reaches the `HTTPError` branch and returns `404` with `{"detail":"Job not found"}`. The second runs `queue_full` and returns `409` with `{"detail":"Try again later","path":"/jobs/retry"}`.

A missing path or method produces a response during [routing](https://github.com/sheptalo/rapis/wiki/Routing). To change those responses, use [outer middleware](https://github.com/sheptalo/rapis/wiki/Middleware).
