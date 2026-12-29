# Hemoglobin

A native desktop REST and gRPC client written in Blood. The window, artwork, editor, request handling, and storage share one implementation across platforms.

## Run

Use Blood 0.0.26 and the native build dependencies for its desktop UI package. From the repository root, run `blood run`. The first build fetches the packages pinned in `package.lock`.

The example requests default to localhost. Start your own service or replace the address before sending.

## Send a request

- **REST** — Choose a method and enter an absolute URL. Edit the query under Params and enter one `Name: value` per line under Headers. A valid JSON body defaults to `application/json` unless you set Content-Type yourself.
- **gRPC** — Enter a server such as `localhost:50051` and a method such as `grpc.health.v1.Health/Check`. Use `https://` for TLS. The default uses server reflection. If reflection is disabled, enter the absolute path to a local file under Schema. Imports resolve relative to that file’s directory. Use an object for a unary message or a JSON array for a finite client stream.
- **Environments** — Open the top-right dropdown and choose **New environment**. Enter a unique name and a base URL, then choose **Save**. To rename or edit an existing environment, select it and reopen the dropdown. Escape cancels unsaved edits. The starter REST requests use `{{base}}`, which resolves when you send. Explicit URLs stay unchanged. Replace the Staging placeholder before using it.
- **Shortcuts** — Command or Control with Enter sends or cancels. Command or Control with S saves the collection.

Only one request runs at a time. Responses are limited to 8 MiB, with a 1,000-message ceiling for gRPC. A gRPC call has a 30-second deadline. The dynamic protobuf mapper supports scalars, nested messages, enums, repeated fields and maps. It does not implement the special JSON representations of all protobuf well-known types.

## Local data

Hemoglobin remembers the active environment across restarts. It stores environment names, base URLs, and the selection in plain JSON under `hemoglobin/environments.json` in the system configuration directory. Keep secrets out of URLs. Saving an environment leaves request drafts untouched.

Save writes the collection as plain JSON under `hemoglobin/requests.json` in the system configuration directory. Closing a tab keeps its request in the collection. Use Save → Delete request to remove it. History and bearer tokens are session-only. The app also omits Authorization, Proxy-Authorization, Cookie and X-API-Key when saving. Other headers, URLs and bodies are stored as entered.

Blood 0.0.26 documents its TLS implementation as early and unaudited. Use this build for development with test data.

## Verify

Run `blood test`, `blood check`, and `blood lint`. Build a standalone executable with `blood build -o target/hemoglobin`.
