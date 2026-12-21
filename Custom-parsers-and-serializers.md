A parser turns request data into handler arguments. A serializer turns a handler result into a `Response`. You can use either independently. Here a parser reads the language from a header and a serializer returns plain text.

## Define the parser

Set `fields` to the names the parser supplies. Setting it to `None` claims the remaining arguments. Set `needs_body = False` for a header-only parser.

At build time, `build(params)` receives one `Param` per assigned argument. Each describes the parameter's `name`, `type`, `required` flag and `default`. This is the place to catch configuration mistakes.

```python
from rapis import BuildError, HTTPError, Param, Parser, Request


class Language(Parser):
    fields = ("language",)
    needs_body = False

    def build(self, params: list[Param]):
        if len(params) != 1 or params[0].type is not str:
            raise BuildError("Language expects a string parameter")

        def parse(req: Request) -> dict:
            value = req.scope.headers.get("x-language", "en")
            if value not in ("en", "es"):
                raise HTTPError(400, "Use en or es")
            return {"language": value}

        return parse
```

At request time, Rapis calls `parse`. The keys in the returned dictionary become handler argument names. The parser handles conversion and validation itself. Here a missing header selects English and an unsupported value produces `400`.

For a parser that reads `request.body`, set `needs_body = True`. You can set `max_body_size` in bytes. When several active body parsers specify limits, Rapis uses the smallest one.

## Define the serializer

`build(tp, status)` receives the return annotation and route status. An unannotated handler supplies `inspect.Parameter.empty`. Here the serializer requires `-> str` so it can safely encode the result as UTF-8.

```python
from rapis import Response, Serializer


class PlainText(Serializer):
    def build(self, tp, status: int):
        if tp is not str:
            raise BuildError("PlainText expects a str return annotation")

        def render(value: str) -> Response:
            headers = [("content-type", "text/plain; charset=utf-8")]
            return Response(status, headers, value.encode("utf-8"))

        return render
```

Both `parse` and `render` are synchronous. Rapis builds these functions once per route, then calls them for each request.

## Putting it together

Attach a child router to your existing `router` so the text serializer applies only to this group. Use `@Language()` on the route that needs the header. Use `@json` to restore JSON for one response.

```python
from rapis import Router, json

greetings = Router()
greetings.serializer = PlainText()


@greetings.get("/hello/{name}")
@Language()
async def hello(name: str, language: str) -> str:
    greeting = "Hola" if language == "es" else "Hello"
    return f"{greeting}, {name}!"


@greetings.get("/languages")
@json
async def languages() -> list[str]:
    return ["en", "es"]


router.include_router(greetings)
```

```bash
curl -i -H 'X-Language: es' http://127.0.0.1:8000/hello/Ada
curl -i -H 'X-Language: fr' http://127.0.0.1:8000/hello/Ada
curl -i http://127.0.0.1:8000/languages
```

| Request | Result |
| --- | --- |
| Spanish greeting | `200` and the text `Hola, Ada!` |
| Unsupported language | `400` and `{"detail":"Use en or es"}` from the exception handler |
| Available languages | `200` and `["en","es"]` from the JSON serializer |

See the [public API](https://github.com/sheptalo/rapis/wiki/Public-API) for the built-in parsers and serializers.
