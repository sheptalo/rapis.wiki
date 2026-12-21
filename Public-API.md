Import these names directly from `rapis`. This page covers the [public exports in 0.2.0](https://github.com/sheptalo/rapis/blob/0.2.0/rapis/__init__.py). Route handlers are async. Exception handlers, parser callbacks and serializer callbacks are synchronous.

## Application and routing

| API | Use |
| --- | --- |
| `App(router, exception_handlers=None)` | Expose the root router as an RSGI application. The optional mapping associates exception classes with synchronous handlers |
| `app.build()` | Compile the router tree and validate configuration. Granian also calls this during RSGI startup |
| `Router(prefix="")` | Group routes, defaults and middleware under a path prefix |
| `router.include_router(router)` | Attach a child router, combining prefixes and inner middleware |
| `router.get(path, status=200)` | Register one HTTP method. The same signature applies to `post`, `put`, `patch` and `delete` |
| `router.route(path, methods=("*",), status=200)` | Register multiple methods or a wildcard |

Set `router.parser` and `router.serializer` before building the app. Add middleware instances to `router.middlewares` or the root's `outer_middlewares`. See [Routing](https://github.com/sheptalo/rapis/wiki/Routing).

## Reading data

| API | Use |
| --- | --- |
| `Request` | Annotate a parameter to receive the current request. Inspect `scope`, `path_params`, `query`, `state`, `body` and `proto` |
| `MsgSpecParser(source="query", fields=None)` | Bind query values or decode a JSON document with `source="body"` |
| `MultipartParser` | Decode form fields and files. Optional `fields` selects argument names. Keyword-only `max_body_size` and `max_parts` default to 8,388,608 bytes and 100 parts |
| `UploadFile` | Receive an uploaded file with `filename`, optional `content_type` and bytes in `data` |

See [Request parameters](https://github.com/sheptalo/rapis/wiki/Request-parameters), [JSON and validation](https://github.com/sheptalo/rapis/wiki/JSON-and-validation) and [Multipart uploads](https://github.com/sheptalo/rapis/wiki/Multipart-uploads).

## Returning data and handling errors

| API | Use |
| --- | --- |
| `Response(status, headers, body)` | Send an HTTP status, a list of string header pairs and a bytes body. Defaults are `200`, a fresh empty list and `b""` |
| `json_response(body, status=200, headers=None)` | Build a JSON `Response` from a mapping with optional extra headers |
| `json` | The default serializer instance. Use `@json` to restore JSON on one route |
| `HTTPError(status, detail="")` | Raise an expected HTTP failure with a JSON detail |
| `BuildError` | Catch a configuration problem raised while building routes |
| `ExceptionHandler[T]` | A synchronous callable taking an exception of type `T` and a `Request` and returning a `Response` |

See [Responses and errors](https://github.com/sheptalo/rapis/wiki/Responses-and-errors).

## Middleware and extensions

| API | Use |
| --- | --- |
| `Handler` | An async callable that takes a `Request` and returns a `Response` when awaited |
| `Middleware` | Protocol for an async callable that takes the next `Handler` and a `Request` |
| `CORSMiddleware` | Configure `allow_origins` (default `("*",)`), `allow_methods` (GET, POST, PUT, PATCH, DELETE) and `max_age` (600 seconds) |
| `GZipMiddleware(minimum_size=1000, compresslevel=5)` | Compress eligible responses for clients that accept gzip |
| `Param` | A handler parameter passed to `Parser.build`, with `name`, `type`, `default` and `required` |
| `Parser` | Implement `build(params)` to return a function from a request to handler keyword arguments |
| `Serializer` | Implement `build(tp, status)` to return a function from a handler result to a response |

See [Middleware](https://github.com/sheptalo/rapis/wiki/Middleware) and [Custom parsers and serializers](https://github.com/sheptalo/rapis/wiki/Custom-parsers-and-serializers).
