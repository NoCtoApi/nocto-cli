# Nocto CLI

Command-line client for the Nocto API gateway (`https://run.noctoapi.com`).

## Install

```bash
npm install -g @nocto/cli
```

Or run it without installing:

```bash
npx github:NoCtoApi/nocto-cli capabilities
```


Requires Node.js 18 or newer. The CLI uses native `fetch` and has no runtime dependencies.

## Quickstart

```bash
nocto login
nocto capabilities
nocto balance
nocto run moderation-multimodal --data '{"input":"Check this post"}'
nocto mcp-config
```

`nocto login` stores the API key and base URL in `~/.nocto/config.json`. You can also set `NOCTO_API_KEY` and `NOCTO_BASE_URL` instead.

List the capability IDs you can pass to `nocto run` with `nocto capabilities`. Full request and response schemas for each capability are in its `doc_schema` from `GET https://noctoapi.com/api/capabilities` and on <https://noctoapi.com/docs>.

## Commands

| Command | Description |
| --- | --- |
| `nocto login` | Save API key and gateway base URL |
| `nocto balance` | Show remaining balance in USD and quota (500000 quota = $1.00), plus used and granted quota |
| `nocto capabilities` | List enabled public capabilities |
| `nocto capabilities --json` | Print the capability catalog as JSON |
| `nocto run <capability-id> --data '<json>'` | Call a capability with a JSON request body (`--json` and `-d` are aliases of `--data`) |
| `nocto run <capability-id> --input '<text-or-json>'` | Set the `input` field of the request body (for example for `moderation-multimodal`); parsed as JSON when it looks like JSON |
| `nocto run <capability-id> --input-file payload.json` | Call a capability with a JSON request body read from a file (`-f` is an alias) |
| `nocto mcp-config` | Print Cursor / Claude Desktop / Codex MCP JSON |

`nocto run` always sets `model` to the capability ID and sends the body as `application/json` to the capability's endpoint.

### Examples

```bash
# Multimodal moderation (JSON)
nocto run moderation-multimodal --data '{"input":[{"type":"text","text":"Check this post"}]}'

# Same call, passing only the input field
nocto run moderation-multimodal --input "Check this post"

# Image watermark removal (JSON with image_url)
nocto run image-watermark-remove --data '{"image_url":"https://cdn.example.com/watermarked.png"}'

# Submit an async video task, then poll it (see below)
nocto run video-watermark-remove --input-file video-task.json
```

### Multipart audio uploads

`audio-asr` and `audio-subtitles-auto` require `multipart/form-data` file uploads. `nocto run` sends JSON only, so call these two capabilities with `curl -F`:

```bash
curl --location 'https://run.noctoapi.com/v1/audio/transcriptions' \
  --header 'Authorization: Bearer <API_KEY>' \
  --form 'model=audio-asr' \
  --form 'file=@sample.mp3' \
  --form 'response_format=verbose_json'
```

### Async video tasks

Video capabilities return a task `id` (`task_...`). Poll `GET https://run.noctoapi.com/v1/videos/<id>` until `status` is `completed`, then download `GET https://run.noctoapi.com/v1/videos/<id>/content`. Both requests need `Authorization: Bearer <API_KEY>`.

```bash
curl --location 'https://run.noctoapi.com/v1/videos/task_xxx' \
  --header 'Authorization: Bearer <API_KEY>'

curl --location 'https://run.noctoapi.com/v1/videos/task_xxx/content' \
  --header 'Authorization: Bearer <API_KEY>' \
  --output result.mp4
```

Result files are guaranteed to stay available for 72 hours from task completion; after that they may be deleted, so download and store them promptly.

## Environment variables

- `NOCTO_API_KEY` overrides the saved API key
- `NOCTO_BASE_URL` overrides the saved gateway base URL (default `https://run.noctoapi.com`)

Send `Authorization: Bearer <key>` through the CLI. Keep keys on the machine that runs the command.
