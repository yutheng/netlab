# Protocol Comparison: NETCONF vs. RESTCONF vs. gNMI

| | NETCONF | RESTCONF | gNMI |
| :--- | :--- | :--- | :--- |
| **Transport and port** | SSH, TCP port 830 | HTTPS, TCP port 443 | gRPC over HTTP/2, TCP port 9339 |
| **Encoding** | XML | JSON (`application/yang-data+json`) | Protocol Buffers (binary protobuf) |
| **Messages for the change** | 5 RPCs (`lock`, `edit-config`, `validate`, `commit`, `unlock`) | 2 HTTP requests (`POST`, `PATCH`) | 1 RPC (`Set`) |
| **Bytes, both ways, for the change** | **2,081 bytes** (1,381 in + 700 out) | **1,062 bytes** (763 in + 299 out) | **194 bytes** (114 in + 80 out) |
| **What an error looks like** | `<rpc-reply>` with `<rpc-error>` containing `error-type`, `error-tag` (e.g. `data-exists`), and `error-message` | HTTP 4xx status code (e.g. `400`, `409`) + JSON `ietf-restconf:errors` body with `error-tag` and `error-message` | gRPC status code (e.g. `INVALID_ARGUMENT`) + plain text error description |
| **What was all-or-nothing** | All staged edits in `<candidate/>` applied together at `<commit/>` | Single HTTP request only (separate requests are not atomic) | All updates/deletes inside a single `Set` RPC |
| **Can you stage a change and apply it later?** | Yes (`<candidate/>` datastore + `<validate/>` + `<commit/>`) | No (changes apply directly to `<running/>`) | No (changes apply immediately on `Set`) |
| **Can you be told when something changes?** | Not built-in to base RPCs (requires optional RFC 5277 notifications) | Not in standard RESTCONF usage (requires optional SSE streams) | Yes, built-in `Subscribe` streaming (`ON_CHANGE` / `SAMPLE`) |
| **You'd choose it for…** | Multi-step transactions, datastore locking, pre-commit validation, and automatic confirmed rollbacks | Simple web/API integrations, quick scripting with `curl` or standard REST tools | High-frequency streaming telemetry and fast, compact config pushes at scale |

## Analysis

### Which protocol used the most bytes, and why?
**NETCONF** used the most bytes (**2,081 bytes** — over 10× gNMI's 194 bytes). XML is verbose because every field requires opening and closing tags along with XML namespace declarations. In addition, making a safe transactional change in NETCONF required **5 separate request/reply round-trips** (`lock`, `edit-config`, `validate`, `commit`, `unlock`), each wrapped in full `<rpc>` and `<rpc-reply>` envelopes.

### Does that matter for one change? For a counter every second from 2,000 switches?
* **For one change:** No. Sending ~2 KB versus 194 bytes takes only milliseconds and has no practical impact on a single configuration update.
* **For a counter every second from 2,000 switches:** Yes, significantly. Polling with NETCONF or RESTCONF requires 2,000 request/reply round-trips every second carrying repetitive XML/JSON headers, consuming substantial CPU and network bandwidth on both the switches and the collector. gNMI eliminates polling requests via persistent push-based `Subscribe` streams and uses compact binary protobuf encoding, reducing bandwidth and CPU overhead by roughly an order of magnitude.
