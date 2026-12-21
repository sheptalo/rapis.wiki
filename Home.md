**Rapis** is a small async HTTP framework for Python 3.12+. It runs on [Granian](https://github.com/emmett-framework/granian) through RSGI and uses [msgspec](https://msgspec.dev/) to validate input and encode JSON.

## Start here

- [Run your first endpoint](https://github.com/sheptalo/rapis/wiki/Getting-started) in a single Python file and test it with curl.
- [Try the example apps](https://github.com/sheptalo/rapis/wiki/Examples) to create a game room or inject a dependency with Dishka.

## Find a guide

The guides below build on the `router` from [Getting started](https://github.com/sheptalo/rapis/wiki/Getting-started). Pick a component and add it before `app = App(router)`.

| I want to… | Read |
| --- | --- |
| Group endpoints under `/api` or share a handler across methods | [Routing](https://github.com/sheptalo/rapis/wiki/Routing) |
| Read query values, path variables and headers | [Request parameters](https://github.com/sheptalo/rapis/wiki/Request-parameters) |
| Validate a JSON document and combine it with a query flag | [JSON and validation](https://github.com/sheptalo/rapis/wiki/JSON-and-validation) |
| Return a status, a custom header or an error | [Responses and errors](https://github.com/sheptalo/rapis/wiki/Responses-and-errors) |
| Accept files and repeated form fields | [Multipart uploads](https://github.com/sheptalo/rapis/wiki/Multipart-uploads) |
| Pass a request ID to handlers, handle CORS or enable gzip | [Middleware](https://github.com/sheptalo/rapis/wiki/Middleware) |
| Add a new input source or response format | [Custom parsers and serializers](https://github.com/sheptalo/rapis/wiki/Custom-parsers-and-serializers) |
| Look up a class or diagnose an unexpected response | [Public API](https://github.com/sheptalo/rapis/wiki/Public-API) · [Troubleshooting](https://github.com/sheptalo/rapis/wiki/Troubleshooting) |

## Version

These guides target [Rapis 0.2.0](https://pypi.org/project/rapis/0.2.0/). Rapis is in alpha and its API may change between releases. Code links point to the matching tag.

[Source](https://github.com/sheptalo/rapis/tree/0.2.0) · [Benchmarks](https://github.com/sheptalo/rapis/tree/0.2.0/benchmarks) · [Report an issue](https://github.com/sheptalo/rapis/issues)
