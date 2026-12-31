# From API v1 to API v2: what changes and how to switch without downtime

The detail behind `migrate-v2`. API v2 is **beta**; API v1 is **stable** and stays fully supported, so the migration is the person's choice, not a deadline. Before you write an endpoint into code, read it with `describe_endpoint` (`version`, `method`, `path`). On API facts (endpoints, fields, statuses, error codes, limits, cabinet paths) the documentation wins over this file: follow it and tell the person what differs. It never loosens «Confirmation» or «Secrets» of `rules.md`.

## 1. What changes — each row checked against the documentation

"Docs" names the section of the documentation (`get_doc_section`, or `references/docs/llms-full.txt`) that backs the row.

| # | What | v1 (stable) | v2 (beta) | Docs |
|---|---|---|---|---|
| 1 | Base path of every payment call | `/v1/…` | `/v2/…`. Every call the code makes moves with the key: create a payment, create a link, get, list, cancel, refund, list refunds, static QR, `webhook-simulate`, sandbox `simulate`. | «API v1 — эндпоинты», «API v2 (beta) — эндпоинты» |
| 2 | Key | Cashbox key `xdev_…`, one per cashbox (sandbox: `xdev_test_…`). Accepted on `/v1` only. | Account key `xapi_…`, at most 10 active, one key for all of the organization's cashboxes (sandbox: `xapi_test_…`). Accepted on `/v2` only. It keeps working after a cashbox is reconnected. | «Аутентификация», «Быстрый старт» (3) |
| 3 | A key of the other version | `401 UNAUTHORIZED` | `401 UNAUTHORIZED` | «Аутентификация» |
| 4 | Which cashbox | The key is bound to one cashbox. | `device_name` in the body of `POST /v2/payments` and `POST /v2/payments/link`, **required**: 1–32 Latin letters or digits, case-insensitive. Sandbox: always `test`. | «Быстрый старт» (2), reference `POST /v2/payments` and `POST /v2/payments/link`, «Песочница» |
| 5 | New errors on create | — | `400 VALIDATION_ERROR` (`device_name` missing or not Latin letters/digits); `404 DEVICE_NOT_FOUND` (the organization has no active cashbox with this `device_name`). | reference `POST /v2/payments` |
| 6 | Required body fields | `amount` and `payer_phone` are marked optional in the v1 reference. | `POST /v2/payments`: `amount`, `device_name`, `payer_phone`. `POST /v2/payments/link`: `amount`, `device_name`. A shop that always sends them changes nothing here. | reference `POST /v1/payments`, `POST /v2/payments` |
| 7 | List cashboxes | Only with an account token (`GET /v1/devices`), not with a payment key. | `GET /v2/devices` with the key: `device_name` and `session_problem_since` of each active cashbox that has a name; with a test key, the cashbox `test`. | reference `GET /v2/devices` |
| 8 | Unchanged | Get and list payments (the `device_name` filter exists in both), cancel, refund, list refunds, `X-Idempotency-Key`, `merchant_order_id` (a new link for the same order cancels the unpaid older ones), statuses, static QR (not in the sandbox). | The same fields and statuses. Only the base path and the key change. | the v1 and v2 reference sections, compared field by field |
| 9 | Webhooks | One subscription list for the organization; payments from v1, v2 and the cabinet all come to it. | The same subscriptions, the same secret, the same signature (HMAC-SHA256 of the raw body, lowercase hex, no `sha256=`), the same body (no status). After an event the code reads the payment: now `GET /v2/payments/{id}` with the v2 key. Nothing to do with the subscription. | «Webhooks» |
| 10 | Going live | Swap the key (`xdev_test_` → `xdev_`). | Swap the key (`xapi_test_` → `xapi_`) and `device_name` (`test` → the cashbox's name). | «Песочница» → «Лимиты, хранение, переход на бой» |

Not part of the migration: online booking, recurring payments and subscriptions (`/v2/subscriptions`, `xsub_…`): answer from the documentation if asked and stop there.

## 2. Find what to change (read-only)

**A search must not be able to print a key or a secret.** Follow `safe-search.md` (in this folder) — all of it, in its order. K comes first, before any file is read: the files-only searches for the key's shape and for a secret written as a literal, both again on `.env.example` by name, with every `.env*` file left out and git-ignored files counted as K. Then every content-mode search leaves out `.env*` and K (and, with a shell, goes through the mask); the lines of a file of K are seen only through its view (`node - FILE '/v1|fetch|KEY|SECRET'`), or not at all; a file of K is never Read, the README and `.env.example` included.

A key in a file of K counts as exposed (`safe-search.md` step 12). The migration fixes it in two ways: the code reads the key from the environment, and the exposed `xdev_` key is among those revoked in section 7, last, after a yes. When a file of K has to change (the client, a script that holds a key), use the shell edit of `safe-search.md` step 13, never Read, Edit or Write.

Names of variables come from `.env.example`, the README and the config code when they are not in K, and from the view when they are.

What to look for:

- **Version in paths.** Every `/v1` in code, scripts, tests, fixtures, README, CI. Find where the version is put: in the path strings (`/v1/payments/link`) or in the base-URL setting (then the setting's default or `.env.example` shows it; its value in `.env` you cannot see, so ask only if the code leaves it open).
- **Keys.** `xdev_`, `XPAYMENT_DEVICE_KEY`, `deviceKey`, `device_key`, `Authorization`/`Bearer`, a database column or table of keys: files only, as above.
- **Where the cashbox is chosen.** One key in one setting (the usual case); a map from branch, shop, user or order to a key; keys stored per merchant in a database. Each key stands for one cashbox: the number of keys is the number of cashboxes to name.
- **The webhook handler's read of the payment** (`GET /v1/payments/{id}`): it must use the same version as the key.
- **Other callers**: cron jobs, refund or cancel screens, static-QR checks, admin scripts.

Report it as a short list: file, line, what it does, what it becomes. Two or three lines about what you found, then the one question.

## 3. The account side (MCP, signed in)

For each cashbox the code uses (they are the organization's, whoever connected them):

1. **Which cashbox.** `list_devices` with `environment: "live"`. One active cashbox: that one, and say so. Several: the names of the keys in `list_api_keys` (`version: "v1"`, `name`, `device_name`), the config and the README often say it; if still unclear, one question with the cashboxes as options. Never find a key's cashbox by printing the key or any part of it (`key_prefix` included).
2. **`device_name`.** Null: ask for one name (1–32 Latin letters or digits, unique among the organization's active cashboxes; suggest one from the cashbox's `name`, e.g. `shop1`) and call `update_device` with `environment: "live"`, `device_id`, `device_name`. Already set: use it as it is. **Never rename a cashbox that has a `device_name`**: every integration that sends the previous name stops working at once.
3. **Sandbox v2 key**: `create_api_key` with `environment: "sandbox"`, `version: "v2"`, `name` = the project's name + «test». The value comes back; write it into `.env` (section 5), never into your reply.
4. **Sandbox v1 key, for the cross-version check** (section 6, step 2): `create_api_key` with `environment: "sandbox"`, `version: "v1"`, `name` = the project's name + «test v1» (in the sandbox it belongs to the test cashbox; leave `device_id` out). Write it into `.env` as **`XPAYMENT_TEST_DEVICE_KEY`**, a temporary name, so that the project's own `XPAYMENT_DEVICE_KEY` (which may hold a live key you must not see or overwrite) stays as it is.
5. **Live v2 key**: `create_api_key` with `environment: "live"`, `version: "v2"` gives a `reveal_url` (valid an hour; the key is made when it is opened). Issue it only when the person is ready to put it on the server (section 6): one live key serves every cashbox of the organization. `API_KEY_LIMIT` (10 active): `list_api_keys`, and offer to revoke an unused one, with a yes.
6. **Cashboxes connected by colleagues** are the organization's: they are in `list_devices`, a missing `device_name` is set the same way (say that their integrations use the cashbox too), and the signed-in person's one `xapi_` key creates payments on all of them. No key per colleague is needed. **The catch is reading**: a payment is read only by the person who made it, and a payment made with an `xdev_` key counts as made by whoever issued that key. So `/v2` with your key answers 404 for a payment made with a colleague's `xdev_` key: the v1 read of the 404 rule (section 4) stays, with the key each such order was made with, until those orders are final. The sandbox cross-check (section 6, step 2) uses your own keys only and cannot show this.

## 4. The code, behind the flag

The rule that makes it safe: **with `XPAYMENT_API_VERSION` unset the shop behaves exactly as before.** Deploying the new code changes nothing until someone sets the flag.

- `XPAYMENT_API_VERSION`: `v1` when unset or empty; `v1` or `v2` only. Any other value: refuse to start, naming the variable and the allowed values.
- `v1`: key from `XPAYMENT_DEVICE_KEY` (keep the project's name), paths `/v1/…`, no `device_name`.
- `v2`: key from `XPAYMENT_API_KEY`, `device_name` from `XPAYMENT_DEVICE_NAME`, paths `/v2/…`, `device_name` in the body of create-payment and create-link. A missing key or name: refuse to start, naming the variable (never a value).
- **One place** decides the path prefix, the key and the body: the client. The webhook handler, cancel, refund and static-QR calls go through it, so the handler's `GET` follows the same version as the key. A `/v2` call with an `xdev_` key (or the reverse) is a 401.
- **The handler's read and a 404 (the 404 rule).** A 404 is answered 2xx (nothing changes) only when no order of the shop has that payment, like the made-up payment of `test_webhook`. A 404 for an order of the shop is never «not ours»: the read went to the version the payment was not made with (an order made before the switch, with no stored version or `v1`, read through `/v2` after the flip; an order made on v2 read through `/v1` after a rollback). Read the payment again through the other version, with that version's key (`XPAYMENT_DEVICE_KEY` for `/v1`, `XPAYMENT_API_KEY` for `/v2`), and map that status. If that read does not answer `200` either, answer 500 and do not mark the delivery processed: xPayment delivers it again, and the failure shows in `list_webhook_deliveries`. An order that stores its version («When a read across versions fails») is read with that version first. This is why both keys stay on the server until every order opened before the switch is final (section 6, step 5).
- `XPAYMENT_BASE_URL` stays as it is, without a version in it.
- A refusal to start prints one line (the names of the settings, or the allowed flag values) and exits non-zero, with no stack trace and no values.
- Do not touch the webhook secret, the signature check, the dedupe by `delivery_id`, the status mapping, the entry point or the start command.
- `.env.example` (names only, empty values) gets `XPAYMENT_API_VERSION`, `XPAYMENT_API_KEY`, `XPAYMENT_DEVICE_NAME`; the README says what the flag does and how to roll back.
- Tests: the project's own, plus tests for both modes of the client (v1 default: `/v1`, no `device_name`, the cashbox key; v2: `/v2`, `device_name`, the account key; a bad flag, and a missing v2 key or name, refuse to start).
- **Several cashboxes**: keep the project's own shape for choosing a cashbox, and swap what it chooses: the cashbox's `device_name`, with the one `XPAYMENT_API_KEY` for all of them. Where the project holds a map of `xdev_` keys, keep the map until the orders opened before the switch are final: the v1 read of the 404 rule needs the key the order was made with.

Node (Express) sketch, as in the sample shop; adapt to the project's stack and style:

```js
// config.js
const VERSIONS = ['v1', 'v2'];
function loadConfig(env = process.env) {
  const apiVersion = (env.XPAYMENT_API_VERSION || 'v1').trim() || 'v1';
  if (!VERSIONS.includes(apiVersion)) throw new Error('XPAYMENT_API_VERSION must be v1 or v2');
  return {
    apiVersion,
    apiKey: (apiVersion === 'v2' ? env.XPAYMENT_API_KEY : env.XPAYMENT_DEVICE_KEY) || '',
    deviceName: env.XPAYMENT_DEVICE_NAME || '',
    // …the rest as it was (port, baseUrl, webhookSecret)
  };
}
const missing = (c) => [!c.apiKey && (c.apiVersion === 'v2' ? 'XPAYMENT_API_KEY' : 'XPAYMENT_DEVICE_KEY'),
  c.apiVersion === 'v2' && !c.deviceName && 'XPAYMENT_DEVICE_NAME', !c.webhookSecret && 'XPAYMENT_WEBHOOK_SECRET'].filter(Boolean);

// xpayment.js
function createClient({ baseUrl, apiVersion = 'v1', apiKey, deviceName, fetchImpl = fetch }) {
  const prefix = `/${apiVersion}`;
  // request(): Authorization: Bearer ${apiKey}, the same timeout and error handling as before
  return {
    createLink: ({ amount, merchantOrderId, idempotencyKey }) =>
      request('POST', `${prefix}/payments/link`, {
        body: { ...(apiVersion === 'v2' && { device_name: deviceName }), amount, merchant_order_id: merchantOrderId },
        idempotencyKey,
      }),
    getPayment: (id) => request('GET', `${prefix}/payments/${encodeURIComponent(id)}`),
  };
}
```

## 5. Writing the variables

Never with Read, Edit or Write: `.env` is not read (rules, «Secrets»). Use a command that prints nothing, one variable at a time, then check with a command that prints only `set` or `missing`:

```sh
node -e 'const fs=require("fs");const [k,v]=process.argv.slice(1);const f=".env";let t=fs.existsSync(f)?fs.readFileSync(f,"utf8"):"";const re=new RegExp("^"+k+"=.*$","m");t=re.test(t)?t.replace(re,()=>k+"="+v):t+(t&&!t.endsWith("\n")?"\n":"")+k+"="+v+"\n";fs.writeFileSync(f,t)' XPAYMENT_API_VERSION v2
node -e 'const t=require("fs").readFileSync(".env","utf8");for(const k of process.argv.slice(1))console.log(k,new RegExp("^"+k+"=.+$","m").test(t)?"set":"missing")' XPAYMENT_API_VERSION XPAYMENT_API_KEY XPAYMENT_DEVICE_NAME
```

(Without Node, the same with `python3 -c`.) A test key goes in as an argument of that command from the tool's answer, and never into your reply. Before writing, make sure `.env` is in `.gitignore`.

## 6. Without downtime, in this order

1. **Code behind the flag** (section 4), flag unset. The person deploys it: nothing changes for their customers.
2. **Sandbox run on v2.** In the local `.env`: `XPAYMENT_API_VERSION=v2`, `XPAYMENT_API_KEY` = the test key, `XPAYMENT_DEVICE_NAME=test` (`XPAYMENT_DEVICE_KEY` stays). Then:
   - the project's tests, with the flag unset and with `v2`;
   - a key check that loads `.env` itself and prints only the outcome: `GET {XPAYMENT_BASE_URL}/v2/devices` with the key; expect `200` and the name `test`;
   - an order through the project running with `v2`: the sandbox payment exists (`list_payments`, `environment: "sandbox"`) with `device_name: "test"`;
   - `simulate_test_payment` with `outcome: "paid"` for it, then the signed event for that payment (the test subscription delivers it when the handler is reachable; otherwise send a locally signed one with the secret from `.env`, printing only the HTTP status): the order becomes `paid`, and the handler's read went to `/v2`;
   - a refund, if the shop makes refunds, and `declined`/`expired` for another order;
   - **reads across versions, both directions** (script A, section 8): a payment made through `/v1` is read through `/v2`, and a payment made through `/v2` is read through `/v1`. The documentation says neither; both must print `200`. Then remove the temporary `XPAYMENT_TEST_DEVICE_KEY` (section 8).
   Afterwards set the local flag back to `v1` (or remove the line). If a step fails, fix the code, not the plan; the sandbox costs nothing. If a direction of the cross-version check fails, **say which**, and change the plan before going on: see «When a read across versions fails» below.
3. **The switch**, in three moves, each confirmed by the person:
   - **Set** `XPAYMENT_API_KEY` (from the live link) and `XPAYMENT_DEVICE_NAME` on the server, flag still unset (v1), and restart. Nothing changes for customers.
   - **Gate** (script B, section 8), run on the server in the service's environment, flag still `v1`. It prints `set`/`missing` for the two names, the HTTP status of `GET /v2/devices`, and whether `XPAYMENT_DEVICE_NAME` is listed and without a session problem. Its output holds no value, so the person can paste it to you. **Flip only on `200` and `listed` with no session problem.** A missing name or key, a `401` (a truncated or wrong key), a name that is not listed (a typo, or not the live cashbox's), or a `session_problem_since`: stop, name the cause and fix it first; the shop is still on v1 and nothing is broken. A session problem is Kaspi's, not the migration's, and would hide behind the switch: have it cleared before flipping.
   - **Flip**: set `XPAYMENT_API_VERSION=v2` and restart. `XPAYMENT_DEVICE_KEY` stays where it is. **Rollback** is one step: set the flag to `v1` (or remove it) and restart; nothing was revoked, so v1 works at once (then see «After a rollback»).
4. **Checks that leave no trace**: the gate again, now with the flag on; `list_api_keys` (live): the new key shows a `last_used_at`; `list_devices`. Orders come from the shop itself; never create or cancel a live payment through the tools. `test_webhook` (live) shows the handler still answers.
5. **Orders opened before the switch.** Their payments finish after it, and their events arrive at a handler that now reads through `/v2`; the sandbox check (step 2) showed whether a `/v2` read of a v1 payment works, and on live a 404 of that read goes to the v1 read (the 404 rule, section 4), never to a 2xx. Before the last step, ask the person to confirm that the first such order ended `paid` (or that none was open), that no order opened before the switch is still open, and that new orders pay normally. If such an order does not end `paid` (its delivery `FAILED` or `EXHAUSTED` in `list_webhook_deliveries`), roll back and see «After a rollback».
6. **Revoke the `xdev_` keys last** (section 7).

### When a read across versions fails

Say plainly which direction failed and the status. Then:

- **`/v2` cannot read a payment made through `/v1`**: every event for an order opened before the switch gets a failed `/v2` read. Answered 2xx as «not found», the event is lost without a trace; answered 500, xPayment tries three times over about six minutes, then the delivery is `EXHAUSTED`; either way a paid order stays unpaid. Keep a v1 reader, as the 404 rule of section 4 says: store the API version on each order when it is created (an order with no stored version is a v1 order), and let the handler read an order with that version's key and prefix. Both keys stay on the server until the orders opened before the switch are final. Or switch at a time when no order is open (ask the person).
- **`/v1` cannot read a payment made through `/v2`**: a rollback leaves the orders made on v2 unreadable. Store the version on each order in the same way, and keep the v2 settings on the server after a rollback until those orders are final.
- Either is a small change to the client and the order (a `version` field on the order), written behind the same flag. Run the sandbox check again and tell the person what changed.

### After a rollback

Reading may have failed while the flag was `v2` (or after the rollback, for orders made on v2). Reconcile before anything else:

1. The shop's open orders (not `paid`, not failed) made or finished since the flip: read each payment again with the version that can read it, or ask `list_payments` (live; filter `merchant_order_id`) for the status; update the orders.
2. `list_webhooks` (live), then `list_webhook_deliveries` for the subscription: look for `FAILED` and `EXHAUSTED` deliveries in that window. An `EXHAUSTED` delivery is not sent again, so the payment's status from step 1 is the truth.
3. Say what you found and fixed, in a few lines.

## 7. The last step: revoking the `xdev_` keys

Only when the person confirms that v2 has run on live as long as they need and section 6, step 5 holds. Never earlier, however the request was worded.

1. `list_api_keys` (live), the keys with `version: "v1"`: show **name** and **device_name** (never `key_prefix`). The list has the keys colleagues issued too. Ask which belong to this project; other systems (a till, a script, a colleague's integration) may use the others. One key at a time.
2. Restate it: «Revoke the v1 key «<name>» of cashbox <device_name>: every request with it is refused from then on, so going back to v1 would need a new key. Yes?» A yes to that, then `revoke_api_key` with `environment: "live"`, `version: "v1"`, `key_id`, `confirmed: true`. Next key, next question.
3. `CONFIRMATION_REQUIRED`: nothing was done, ask. `KEY_NOT_FOUND` or `KEY_ALREADY_REVOKED`: read `list_api_keys` and say what is there.
4. Leave the sandbox `xdev_test_` keys alone unless asked. Tell the person to delete `XPAYMENT_DEVICE_KEY` from the server's settings, and offer once to remove the v1 branch and the flag from the code (a small change: v1 stays stable, but a branch whose key is revoked cannot work).

## 8. Check scripts (they print statuses and names, never a key)

Run them with Node in the project folder (each loads `.env` itself without overriding set variables; on a server the service's environment is used). Projects in Python or PHP: the same calls in a short script of the project's stack.

**Script A, reads across versions (sandbox).** Needs `XPAYMENT_API_KEY` (a `xapi_test_` key) and `XPAYMENT_TEST_DEVICE_KEY` (a `xdev_test_` key) in `.env`:

```sh
node - <<'EOF'
if (require('node:fs').existsSync('.env')) process.loadEnvFile('.env');
const e = process.env;
const base = (e.XPAYMENT_BASE_URL || 'https://api.xpayment.kz').replace(/\/+$/, '');
const call = async (method, path, key, body) => {
  try {
    const res = await fetch(base + path, { method, headers: { Authorization: `Bearer ${key || ''}`, 'Content-Type': 'application/json' }, body: body && JSON.stringify(body), signal: AbortSignal.timeout(10000) });
    return { status: res.status, json: await res.json().catch(() => null) };
  } catch { return { status: 0, json: null }; }
};
(async () => {
  const v1 = e.XPAYMENT_TEST_DEVICE_KEY, v2 = e.XPAYMENT_API_KEY, tag = Date.now();
  const a = await call('POST', '/v1/payments/link', v1, { amount: 100, merchant_order_id: `xcheck-a-${tag}` });
  const aRead = a.json?.payment_id ? await call('GET', `/v2/payments/${a.json.payment_id}`, v2) : { status: '-' };
  const b = await call('POST', '/v2/payments/link', v2, { device_name: 'test', amount: 100, merchant_order_id: `xcheck-b-${tag}` });
  const bRead = b.json?.payment_id ? await call('GET', `/v1/payments/${b.json.payment_id}`, v1) : { status: '-' };
  console.log('made on v1:', a.status, '| read on v2:', aRead.status);
  console.log('made on v2:', b.status, '| read on v1:', bRead.status);
})();
EOF
```

Expect `200` four times. Then remove the temporary variable without printing anything:

```sh
node -e 'const fs=require("fs");const k=process.argv[1];fs.writeFileSync(".env",fs.readFileSync(".env","utf8").split("\n").filter(l=>!l.startsWith(k+"=")).join("\n"))' XPAYMENT_TEST_DEVICE_KEY
```

**Script B, the gate before the flip (live, on the server, flag still `v1`).**

```sh
node - <<'EOF'
if (require('node:fs').existsSync('.env')) process.loadEnvFile('.env');
const e = process.env;
for (const k of ['XPAYMENT_API_KEY', 'XPAYMENT_DEVICE_NAME']) console.log(k, e[k] ? 'set' : 'missing');
(async () => {
  const base = (e.XPAYMENT_BASE_URL || 'https://api.xpayment.kz').replace(/\/+$/, '');
  let res;
  try {
    res = await fetch(base + '/v2/devices', { headers: { Authorization: `Bearer ${e.XPAYMENT_API_KEY || ''}` }, signal: AbortSignal.timeout(10000) });
  } catch { console.log('GET /v2/devices: no answer'); return; }
  console.log('GET /v2/devices:', res.status);
  if (res.status !== 200) return;
  const list = (await res.json().catch(() => ({}))).devices || [];
  const mine = list.find((d) => String(d.device_name).toLowerCase() === String(e.XPAYMENT_DEVICE_NAME || '').toLowerCase());
  console.log('XPAYMENT_DEVICE_NAME:', mine ? 'listed' : 'not listed', mine && mine.session_problem_since ? '(session problem)' : mine ? '(session ok)' : '');
})();
EOF
```
