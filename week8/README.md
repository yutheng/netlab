# Week 8 — Data Modeling with YANG (`pyang` & `yanglint`)

- **Student ID Suffix (`NN`):** `15`
- **Assigned IPv4 Prefix Block:** `10.15.0.0/16`
- **YANG Module:** `wic2005-intent.yang` (`urn:um:fsktm:wic2005:intent`)

---

## Repository & Deliverables Structure

- `wic2005-intent.yang` — Revision 2 YANG data model enforcing site, VLAN (`2..4094`), `10.15.0.0/16` prefix constraints, `min-elements`, and cross-field `when`/`must` rules.
- `old/wic2005-intent.yang` — Revision 1 baseline YANG module used for backward-compatibility checks (`pyang --check-update-from`).
- `validate.py` — Translates `intent.yaml` into RFC 7951 JSON (`to_json()`) and validates it against `wic2005-intent.yang` via `yanglint`.
- `sync.py` — Reconciles `intent.yaml` with the lab API (`http://api:8000`) behind the `validate()` pre-flight gate.
- `tests/` — Positive (`good.yaml`) and single-error negative test cases (`bad-*.yaml`).
- `evidence/` — Captured validation outputs (`tests.txt`, `gate.txt`, `update.txt`).

---

## G5 — Design & Architecture Questions

### 1. What rule couldn't your YANG model express (for example, rejecting `10.15.40.5/24` as a network address), and where should that rule live instead?

YANG has no built-in bitwise `AND` arithmetic (`address & netmask == network_address`) to verify that all host bits are zero for an arbitrary prefix length. Because `inet:ipv4-prefix` and regex `pattern` statements only validate string syntax, `validate.py` (`yanglint`) accepts `10.15.40.5/24` (and `10.15.99.5/24`) as `VALID` even though `.5` sets host bits inside a `/24` subnet. Bitwise subnet boundary checks—along with stateful cross-checks such as verifying that an ACL subnet matches a defined VLAN subnet or detecting shadowed ACL rules—belong in the controller or API backend written in a general-purpose programming language, such as Python's `ipaddress.ip_network(..., strict=True)` check in `labapi.py` that rejects `10.15.40.5/24` with HTTP `422 Unprocessable Entity`.

### 2. Your address rule is about your own block. How would one model, shared by the whole class, express "addresses from the owner's block"?

Instead of hardcoding `10.15.` inside a regex, a single class-wide YANG model can parameterize the owner's block inside the data tree itself by adding an owner field under `site` (such as `owner-prefix-base`, e.g., `"10.15."`) and attaching an XPath `must` constraint (`starts-with(., current()/../../owner-prefix-base)`) to every VLAN `subnet` and ACL `src` and `dst` leaf so every student's `intent.yaml` validates against the exact same `.yang` schema using their own declared prefix. However, because a static YANG schema cannot authenticate who submitted a file, the API or controller layer must also bind the caller's authenticated API key or token to their assigned `10.NN.0.0/16` block at runtime so one student cannot claim another student's prefix.

### 3. In Week 7's lab API, which data would be `config false` if it had a YANG model? Name three things.

In YANG, `config false` marks read-only operational state generated at runtime by the running system rather than declared by an administrator in `intent.yaml`. Three concrete examples from the Week 7/8 lab API are the audit and change-log metadata recorded automatically upon state changes (`seq`, `time`, `writes`, and HTTP `status`), the server-assigned sequential integer `id` generated when creating ACL entries via `POST /api/v1/acl/entries`, and the live service readiness telemetry returned by `GET /api/v1/health` (such as `"status": "ok"`).

### 4. Week 7's API answered a bad VLAN with a `422`. If the API validated against your model, what would that answer tell the client that it can't now?

If the API validated payloads directly against `wic2005-intent.yang` via `libyang` or RESTCONF instead of returning a generic HTTP `422` from opaque server-side Python checks, the response would pinpoint the exact schema path (XPath) to the offending node (such as `/wic2005-intent:intent/vlans/vlan[id='5000']/id`) and identify the exact constraint violated—whether a `range` bound (`2..4094`), a regex `pattern` (`10.15.0.0/16`), a `min-elements` count, or a cross-field `when`/`must` rule along with its custom `error-message`. It would also provide standardized, machine-readable protocol tags (`error-tag` and `error-app-tag`) so automation clients can handle errors programmatically, while giving clients a published YANG contract they can validate against locally before sending any network request.

### 5. Which change in G4 would break your `sync.py`, or someone else's client — and why didn't yours?

A backward-incompatible schema change in G4—such as adding a new `mandatory true` leaf, removing or renaming an existing field, changing a leaf's type, or tightening an existing `range` or `pattern`—would break both `sync.py` and any other client submitting Revision 1 intent files, because `yanglint` would reject the payload at the pre-flight gate and `to_json()` would not supply the new mandatory field. My `sync.py` did not break because the final Revision 2 of `wic2005-intent.yang` only added an optional leaf without removing, renaming, or tightening any existing nodes (verified as `COMPATIBLE` by `pyang --check-update-from`, after reverting the temporary breaking change tested for `evidence/update.txt`), and because `to_json()` and `sync.py` translate only present fields and reconcile the core `vlans` and `acl` lists without failing when optional leaves are omitted.

### 6. Your network later gains a measured value for each entry, such as the round-trip time to a server. Is it configuration or state? How is that marked in YANG, and which NMDA datastore would you read it from?

A measured round-trip time (RTT) is operational state rather than configuration because it is measured dynamically by the live network at runtime rather than set by an administrator. In YANG, this is marked by adding the `config false;` statement to the leaf definition (for example, `leaf rtt-ms { type uint32; units "milliseconds"; config false; }`), and in an NMDA-compliant architecture (RFC 8342) you would read it from the `<operational>` datastore, which exposes live runtime telemetry and `config false` state alongside applied configuration.y

## AI Assistance Declaration

- **Tool Used:** Google Gemini
- **Purpose & Scope:** Used for conceptual guidance on YANG data modeling constructs (`pyang`, `yanglint`, `must`/`when` XPath constraints, revision compatibility, and NMDA datastores), troubleshooting validation errors, and refining the clarity and structure of the `README.md` explanations.
- **Verification:** All YANG schemas (`wic2005-intent.yang`), Python scripts (`validate.py`, `sync.py`), negative test cases, and evidence logs were independently implemented, executed, and verified against the lab Docker environment and test suite (`pyang` and `yanglint`).
