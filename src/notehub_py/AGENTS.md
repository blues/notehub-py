# AGENTS.md

Guidance for AI coding agents writing Python applications that call the
Notehub API with this SDK. To change the SDK itself, see
[Working on this repository](#working-on-this-repository).

- Package: `notehub-py` on PyPI, imported as `notehub_py`. It is generated
  from the Notehub OpenAPI spec.
- Notehub API: https://api.notefile.net
- Prefer retrieval to memory. Take every endpoint, method, parameter and model
  field name from this SDK's API reference (`src/docs/*.md` in the repository,
  linked below) or the Notehub API reference, never from training data.

## Install

```sh
python3 -m pip install notehub-py
```

## Authenticate

These examples authenticate with a Notehub personal access token (PAT),
created in Notehub under "API Access" in the user menu. Read it from the environment and
pass it to a `Configuration`; every API class built on that configuration sends it.

```python
import os

import notehub_py

configuration = notehub_py.Configuration(access_token=os.environ["NOTEHUB_TOKEN"])
```

A PAT can do what its "Limit Access To" setting allows, chosen when the
token is created; the default is everything its user can do. Suggest the
narrowest setting that works, such as Viewer Privileges in One Project for
an app that only reads. Never commit a token or print it.

## Common calls

Methods are synchronous and snake_case. Pass required parameters
positionally, then optional ones as keyword arguments. Open an `ApiClient` in
a `with` block, and build each API class from it. The examples read the
ProjectUID and DeviceUID from the environment, so ask the user for both.

```python
project_uid = os.environ["NOTEHUB_PROJECT_UID"]
device_uid = os.environ["NOTEHUB_DEVICE_UID"]
```

List a project's devices (`DeviceApi.get_devices`):

```python
with notehub_py.ApiClient(configuration) as api_client:
    response = notehub_py.DeviceApi(api_client).get_devices(project_uid, page_size=50)
    for device in response.devices:
        print(device.uid, device.product_uid)
```

Fetch a project's events (`EventApi.get_events`):

```python
with notehub_py.ApiClient(configuration) as api_client:
    response = notehub_py.EventApi(api_client).get_events(
        project_uid, files="sensors.qo", page_size=100
    )
    for event in response.events:
        print(event.device, event.when, event.body)
```

To page through events, either raise `page_num` (1, 2, ...) until `has_more`
is false, or start with `cursor="0"` (or a Unix time in microseconds, as a
string) and pass each response's `next_cursor` back as `cursor` until
`has_more` is false. A cursor returns events in order of modification time
and can't be combined with `page_num`, `sort_by` or `sort_order`.

Send data to a device by adding a Note to an inbound Notefile
(`DeviceApi.add_qi_note`). Notecard receives it on its next sync:

```python
with notehub_py.ApiClient(configuration) as api_client:
    notehub_py.DeviceApi(api_client).add_qi_note(
        project_uid, device_uid, "data.qi", notehub_py.NoteInput(body={"led": True})
    )
```

## Don't

- Don't invent endpoints, methods, parameters or fields. If the API docs
  (`src/docs/`, linked below) don't list a name, it doesn't exist in this SDK.
- Don't hard-code a token, ProjectUID or DeviceUID. Read them from the
  environment or configuration.
- Don't catch and ignore `notehub_py.ApiException`. It carries `status` and
  `body`, which say why Notehub refused the request.
- Don't use `add_qi_note` for a `.db` Notefile; use `add_db_note` or
  `update_db_note`. `add_qi_note` is for inbound `.qi` Notefiles.
- Don't page through a whole project to find one thing. Filter with `files`
  (a comma-separated string), `start_date` and `end_date` (whole Unix seconds,
  such as `int(time.time())`), or `device_uid`, `fleet_uid`, `sensor_uid`,
  `event_uid`, `session_uid` and `serial_number`, which take lists, even for
  one value.

## Docs and tools

- Notehub MCP, `https://mcp.notehub.io/mcp` (requires signing in to Notehub):
  work with a project's devices, events and data.
- Blues Expert MCP, `https://mcp.blues.io/expert/mcp` (no sign-in): Blues
  docs, and `api_validate` for Notecard requests.
- SDK guide: <https://dev.blues.io/tools-and-sdks/notehub-sdks/notehub-py-library.md>.
  Notehub API reference: <https://dev.blues.io/api-reference/notehub-api.md>.
  Any dev.blues.io page has a markdown twin: append `.md` to its URL.
- API docs: <https://github.com/blues/notehub-py/tree/main/src/docs>, one page
  per API class and model, with an example for every method. Devices, Notes and
  Notefiles are in `DeviceApi.md`, events in `EventApi.md`, and fleets,
  products and firmware in `ProjectApi.md`.
- Where sources disagree, the generated code decides what this SDK accepts and
  returns, and the Notehub API reference decides what an endpoint does.

## Working on this repository

Only when changing this SDK's own source or templates:

- Follow [CONTRIBUTING.md](https://github.com/blues/notehub-py/blob/main/CONTRIBUTING.md).
- `src/` is generated by openapi-generator from `openapi.yaml`; never edit it
  by hand. Change `openapi.yaml`, `lib_template/` or `config.json` instead,
  then run `python3 scripts.py generate_and_format`.
- `AGENTS.md` at the repository root is the source of the copy in
  `src/notehub_py/AGENTS.md`. `generate_package` refreshes the copy; edit only
  the root file.
