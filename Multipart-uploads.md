Install the multipart extra in the environment where Granian runs. A multipart endpoint can accept ordinary text fields and multiple files in the same request.

```bash
python -m pip install 'rapis[standard,multipart]==0.2.0'
```

## Choose a field type

The parameter name matches the part name sent by the client. The annotation controls whether a name may appear more than once.

| Parameter | Input |
| --- | --- |
| `title: str` | One text part |
| `count: int = 1` | Text converted to an integer, with a default when omitted |
| `tags: list[str]` | Repeated text parts in order |
| `file: UploadFile` | One uploaded file |
| `files: list[UploadFile]` | Repeated file parts, all named `files` |

A text part uses its declared charset or UTF-8. An `UploadFile` exposes `filename`, `content_type` (possibly `None`) and `data` as bytes. Clients supply the name and media type. Choose your own storage path and verify the contents before using them.

## Configure the parser

Rapis buffers the form in memory. `max_body_size` applies to the whole encoded body, including text, headers and boundaries. `max_parts` counts every part. The defaults are 8 MiB and 100 parts.

```python
from rapis import MultipartParser, UploadFile

attachments = MultipartParser(max_body_size=1024 * 1024, max_parts=4)
```

This parser allows up to 1 MiB and four parts. One title leaves room for three file parts. The parser reads the files into memory and leaves storage to the handler.

## Putting it together

Use `attachments` as a decorator below the route decorator on your existing `router`. This handler returns each filename and byte count.

```python
@router.post("/attachments", status=201)
@attachments
async def upload(title: str, files: list[UploadFile]) -> dict:
    return {
        "title": title,
        "files": [
            {"name": file.filename, "bytes": len(file.data)}
            for file in files
        ],
    }
```

Create two small files in an empty directory. Repeat the name `files` and let curl generate the multipart boundary.

```bash
printf 'hello' > first.txt
printf 'hi' > second.txt
curl -sS http://127.0.0.1:8000/attachments \
  -F 'title=Notes' -F 'files=@first.txt' -F 'files=@second.txt'
```

The server returns `201`.

```json
{"title":"Notes","files":[{"name":"first.txt","bytes":5},{"name":"second.txt","bytes":2}]}
```

Sending two `title` parts produces `400` because `title` is a scalar. A request with the wrong media type returns `415`. For `413`, check [which limit was reached](https://github.com/sheptalo/rapis/wiki/Troubleshooting).

To add a query flag, declare a handler parameter such as `preview: bool = False` and add `@MsgSpecParser("query", fields=("preview",))` immediately above `@attachments`. See [combining parsers](https://github.com/sheptalo/rapis/wiki/JSON-and-validation).
