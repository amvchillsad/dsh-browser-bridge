# dsh-browser-bridge

**English** | [Русский](README.md)

A plugin for **DeepSeek Harness**: it gives the agent a real browser. A Session
attaches to an already running Chromium over the DevTools protocol and receives
tools for navigation, clicking, typing, page snapshots, console and network
inspection. The browser keeps your own sign-ins: the plugin never types
credentials for you and never stores passwords.

- Version: **1.0.0**
- Tested on: DSH Desktop **0.2.2-rc.5**, Windows
- Dependencies: `@deepseek-ai/dsh-browser-use@0.2.2-rc.5` and
  `@deepseek-ai/dsh-experimental-browser-use-playwright-mcp@0.2.2-rc.5`
  (which pulls `@playwright/mcp@0.0.80`)
- Kind: configuration-only bundle, no Host or Client half
- License: MIT

## Installation

### 1. From a folder (for edits)

```powershell
dsh plugin --profile desktop add "C:\Users\<user>\.dsh\plugins\dsh-browser-bridge"
```

Or in the app: **Plugins → Add plugin** and point it at the folder. The profile
keeps a link, so configuration edits are picked up, but the folder must not be
moved or deleted.

### 2. By the agent through plugin_manager

The same path as an absolute value in `install_bundle`. This is how it was
developed: one step installs the dependencies and enables the bundle.

### 3. From an archive

```powershell
pnpm pack
dsh plugin --profile desktop add "dsh-browser-bridge-1.0.0.tgz"
```

Packing into `.tgz` was not tested for this plugin; folder installation was.

After installation, start the browser (next section) and open a **new Session**.
An already running Session gets no tools: the provider starts its MCP server
when the Agent is created.

## Starting the browser

This is the second required step: the browser must run with a debugging port.

```powershell
# Edge
& "${env:ProgramFiles(x86)}\Microsoft\Edge\Application\msedge.exe" `
  --remote-debugging-port=9222 `
  --user-data-dir="$env:LOCALAPPDATA\dsh-edge-profile"
```

A separate `--user-data-dir` is mandatory: recent Chromium builds refuse
debugging on the default profile, and your everyday profile is busy with the
browser itself anyway. Sign in to the services you need once in that window;
every later Session reuses the prepared profile. The port is not fixed: it lives
in `cordis.patch.yml`.

## What it can do

| Group | Tools |
|---|---|
| Navigation | `browser_navigate`, `browser_navigate_back`, `browser_tabs`, `browser_wait_for`, `browser_resize` |
| Reading the page | `browser_snapshot`, `browser_find`, `browser_take_screenshot`, `browser_console_messages`, `browser_network_requests`, `browser_network_request` |
| Actions | `browser_click`, `browser_type`, `browser_press_key`, `browser_hover`, `browser_drag`, `browser_drop`, `browser_select_option`, `browser_fill_form`, `browser_file_upload`, `browser_handle_dialog` |
| Scripts and control | `browser_evaluate`, `browser_run_code_unsafe`, `browser_close` |

Twenty-four tools in total; in the request catalog they carry the
`mcp__playwright-mcp__` prefix. Ordinary sites, loopback services and pages
behind a login all work.

## Configuration

The `browser-playwright` row in `cordis.patch.yml` is a union of two shapes taken
from `BrowserMcpConfig`:

| Field | Default | Meaning |
|---|---|---|
| `mode` | required | `attach` connects to a running browser, `launch` starts its own |
| `endpoint` | none | for `attach`: `http://127.0.0.1:9222` or a DevTools WS address |
| `headless` | `true` | for `launch`: hide the browser window |
| `executablePath` | auto-detected | for `launch`: path to `opera.exe`, `msedge.exe` or `chrome.exe` |
| `toolCallTimeoutMs` | client default | timeout of one tool call |

Example: own browser instead of attaching:

```yaml
- id: browser-playwright
  name: '@deepseek-ai/dsh-experimental-browser-use-playwright-mcp'
  config:
    mode: launch
    headless: false
    executablePath: 'C:\Program Files (x86)\Microsoft\Edge\Application\msedge.exe'
```

In `launch` mode every Session gets an isolated clean browser: no sign-ins there,
so use `attach` when you need your own accounts.

## Storage and privacy

- The plugin writes nothing to disk: no settings, no history, no cookies. The
  whole session lives in the browser profile you named in `--user-data-dir`.
- Only the debugging address is stored in the DSH configuration.
- While the debugging port is open, any process on the machine can connect to
  that browser and act as your accounts. Keep the window open only while you
  work and close it afterwards.
- Page snapshots, texts and network responses reach the model context like any
  other tool result, so they are sent in the request to the LLM. Worth keeping in
  mind on pages with personal data.

## Limitations

- The provider packages are experimental and pinned to DSH `0.2.2-rc.5`. On
  another build check compatibility first: their versions are declared through
  `peerDependencies` on the DSH packages.
- Attachment to a running browser is exclusive: one live Session holds the
  browser, other Sessions get no browser tools until it finishes.
- With no browser on the configured port, the Session simply starts without the
  tools; nothing fails.
- There is no allowlist: the agent can open anything that opens in that profile.
- The plugin neither starts nor stops the browser; that is up to you.
- `browser_snapshot` on heavy pages returns a large YAML document and burns
  tokens. For precise checks `browser_evaluate` with a short expression is
  cheaper.

## Development

```
package.json         manifest, dependencies, bundle declaration
cordis.patch.yml     inserts the browser-use and browser-playwright rows
locale/en.json       title and description for the Plugins list
locale/ru.json       the same in Russian
docs/DETAIL.md       the detail page with its image
docs/DETAIL.ru.md    its Russian version
icon.svg             icon
.npmrc               node-linker=hoisted for dependencies inside the folder
```

Dependencies install inside the plugin folder, otherwise the rows do not resolve:

```powershell
node <path to node.exe> <path to pnpm.mjs> install --dir <plugin folder>
```

Editing `cordis.patch.yml` is picked up by profile recomposition. Replacing
dependency files requires an app restart: the provider modules are already loaded
into the process.

## License

MIT, see [LICENSE](LICENSE).
