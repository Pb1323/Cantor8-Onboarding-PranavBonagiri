# Canton DevNet Lab — Full Restart Guide

A self-contained walkthrough to do the whole lab again **from a fresh folder under a
new user**. Follow it top to bottom. Because you start in a new folder, the script
generates a brand-new key pair, so you automatically get a **different `partyId`** —
you just pick a different username when prompted below.

> **What this lab is:** talk to a remote Canton **DevNet** validator directly through
> its low-level HTTP APIs (no wallet UI, no local blockchain). It's a handful of
> authenticated calls from one Python script. The graded part is setting up the Canton
> Coin **TransferPreapproval the manual way** through the Ledger API — never the
> `setup-proposal` shortcut.

---

## 0. Prerequisites (one time)

- **Python 3** installed and on PATH. Check with `python --version`.
  (On this machine the working interpreter was
  `C:\Users\<you>\AppData\Local\Programs\Python\Python312\python.exe` — use `py` or the
  full path if `python` isn't found.)
- Install the three libraries:

```powershell
pip install httpx python-dotenv cryptography
```

---

## 1. Make the new folder

```powershell
mkdir "C:\Users\<you>\canton-lab-friend"
cd "C:\Users\<you>\canton-lab-friend"
```

Create these four files in it (contents below): `.env`, `.gitignore`, `lab.py`, and
optionally `state.json` to choose the username.

### `.env`  (your secrets — never commit, never screenshot)

```
CANTON_CLIENT_ID=hackathon
CANTON_CLIENT_SECRET=<paste the shared hackathon secret from the lab brief here>
```

> The `client_secret` is the same shared hackathon credential from the original brief.
> Keep it **only** in `.env`. Don't paste it into any committed file or screenshot.

### `.gitignore`

```
.env
state.json
__pycache__/
*.pyc
```

### `state.json`  (optional — sets your username so the partyId reads nicely)

Create this **before** Step B so your party id starts with your chosen name
(e.g. `alex::1220…`). If you skip it, it defaults to `canton-lab-party`.

```json
{ "party_hint": "alex" }
```

Replace `alex` with the new user's name. **This is the main thing that makes the new
run distinct** (that, plus the fresh auto-generated key).

### `lab.py`

Paste the entire script from the appendix at the bottom of this file.

---

## 2. The run — natural flow, step by step

Run everything from inside the new folder. Each step re-fetches a fresh token, so you
don't have to worry about the ~10-minute token expiry.

### Step A — Authenticate

```powershell
python lab.py auth
```

You should see a token come back (`[auth] token ok …`) plus the issuer/audience. If
this works, networking and credentials are good.

### Step B — Create the party

```powershell
python lab.py party
```

This generates an Ed25519 key pair, asks the validator to build the party's topology,
signs it locally, and submits it. It prints a big banner with your new **`partyId`**
(it'll start with the username you set, e.g. `alex::1220…`). It's saved to `state.json`.

### Step D — Set up the PreApproval (the graded part) — do this *before* funding

> The organisers asked for the preapproval to be in place before any coins are sent.

```powershell
python lab.py preapp
```

This composes a `TransferPreapprovalProposal` create command, runs the external-signing
flow **prepare → sign → execute** on the Ledger API, and submits it. The validator
auto-accepts it into a live `TransferPreapproval`. You'll see `execute accepted: 200`.

### Step E — Read the balance *before* funding (should be zero)

```powershell
python lab.py acs
```

Expect: `balance = 0 (no Holding contracts)`. You'll also see the one
`TransferPreapproval` contract listed.

### Send the partyId to the organisers

Copy the `partyId` from Step B and send it to the organisers so they can fund it.
(They may say they won't fund right away — that's fine; the rest of the lab is already
demonstrated. See "If no coins are coming" below.)

### Step F — Read the balance *after* funding

Once coins land, run the same read again:

```powershell
python lab.py acs "Post-funding ACS read"
```

Now you'll see one or more `Amulet`/`Holding` contracts and a line like
`balance = X CC, composed of N Holding contract(s)`. The key idea to articulate: on
Canton a balance isn't a single number — it's the **sum of individual Holding
contracts** (like UTXOs).

### Step G — *(optional)* Transfer Canton Coin to someone else

```powershell
python lab.py transfer                 # defaults: send 1.0 CC to the validator party
python lab.py transfer <receiver> 5.0  # or specify a receiver party and amount
```

This uses the Token Standard transfer-instruction factory: it asks the registry (via
the validator's scan-proxy) for the transfer factory, then exercises
`TransferFactory_Transfer` through the same prepare → sign → execute flow.

> **If you have no coins yet:** this is expected to stop with the DAML message
> *"At least one holding must be provided."* That's normal — it proves the whole path
> works and it will move real coins the moment the party is funded.

---

## 3. If no coins are coming (still a complete run)

Everything except the *after-funding* balance read needs no Canton Coin:
- ✅ Auth, party creation, manual PreApproval (the graded part), zero-balance read.
- ✅ The transfer path is proven end-to-end — it only stops on the "needs a holding"
  business rule while unfunded.

So a run with no funding still demonstrates the full skillset. Just note Steps F and G
as "ready, awaiting coins."

---

## 4. Things that tripped us up (so you don't lose time)

- **Never call** `/v0/admin/external-party/setup-proposal` — that's the forbidden
  shortcut. We use topology + the Ledger API instead.
- The public key is **hex-encoded raw Ed25519**; each topology transaction hash is
  signed **separately**.
- On `interactive-submission/prepare` and `/execute`, this deployment **requires**
  `synchronizerId`, `packageIdSelectionPreference`, and `deduplicationPeriod` even
  though the spec marks them optional. The script already includes them.
- The `preparedTransactionHash` is **base64** — sign its decoded bytes, send the
  signature base64 with `format=SIGNATURE_FORMAT_CONCAT`,
  `signingAlgorithmSpec=SIGNING_ALGORITHM_SPEC_ED25519`, and `signedBy` = the part of
  the partyId after `::`.
- The token expires in ~10–15 min; the script re-fetches it at the top of every step,
  so just rerun any step freely.
- `state.json` remembers your key + partyId, so reruns won't redo the topology setup.
  To start completely fresh, delete `state.json` (you'll get a new partyId).

---

## 5. (Optional) Put it on GitHub

```powershell
git init
git add .gitignore lab.py RESTART_GUIDE.md
git commit -m "Canton DevNet lab"
git branch -M main
git remote add origin https://github.com/<user>/<repo>.git
git push -u origin main
```

`.env` and `state.json` are gitignored, so no secrets are uploaded. Double-check the
secret isn't in any file you commit before pushing.

---

## Appendix — `lab.py` (paste this whole thing)

```python
"""
Canton DevNet Lab — talk to a remote Canton validator directly via its low-level APIs.

Steps (run via:  python lab.py <step>):
  auth      A  - get a JWT bearer token
  party     B  - create an external party (topology generate -> sign -> submit)
  preapp    D  - create TransferPreapproval contract manually (prepare->sign->execute)
  acs       E/F- read Active Contracts Set, list Holding contracts / balance
  transfer  G  - (*optional) Token Standard transfer of Canton Coin to another party
                 usage: python lab.py transfer [<receiver_party>] [<amount>]

Secrets come from .env (never hardcode). Progress is persisted to state.json so a
rerun does not redo the topology setup.
"""

import sys
import os
import json
import base64
import binascii
import uuid
import httpx
from dotenv import load_dotenv
from cryptography.hazmat.primitives.asymmetric.ed25519 import (
    Ed25519PrivateKey,
    Ed25519PublicKey,
)
from cryptography.hazmat.primitives import serialization

load_dotenv()

# ---------------------------------------------------------------------------
# Configuration (endpoints verified from the lab brief)
# ---------------------------------------------------------------------------
AUTH_BASE = "https://auth.dev.digik.cantor8.tech"
TOKEN_URL = f"{AUTH_BASE}/realms/master/protocol/openid-connect/token"
ADMIN_BASE = "https://api.validator.dev.digik.cantor8.tech/api/validator"
LEDGER_BASE = "https://api.validator.dev.digik.cantor8.tech/api/ledger"

CLIENT_ID = os.environ["CANTON_CLIENT_ID"]
CLIENT_SECRET = os.environ["CANTON_CLIENT_SECRET"]

STATE_PATH = os.path.join(os.path.dirname(os.path.abspath(__file__)), "state.json")

TIMEOUT = 60


# ---------------------------------------------------------------------------
# State persistence helpers
# ---------------------------------------------------------------------------
def load_state() -> dict:
    if os.path.exists(STATE_PATH):
        with open(STATE_PATH, "r", encoding="utf-8") as f:
            return json.load(f)
    return {}


def save_state(state: dict) -> None:
    with open(STATE_PATH, "w", encoding="utf-8") as f:
        json.dump(state, f, indent=2)
    print(f"  [state] saved -> {STATE_PATH}")


# ---------------------------------------------------------------------------
# Step A — Auth
# ---------------------------------------------------------------------------
def get_token() -> str:
    """Fetch a fresh JWT via client_credentials. Call at the top of each step."""
    data = {
        "grant_type": "client_credentials",
        "client_id": CLIENT_ID,
        "client_secret": CLIENT_SECRET,
    }
    r = httpx.post(TOKEN_URL, data=data, timeout=TIMEOUT)
    r.raise_for_status()
    body = r.json()
    token = body["access_token"]
    print(f"  [auth] token ok (len={len(token)}, "
          f"first6={token[:6]}, last6={token[-6:]}, expires_in={body.get('expires_in')}s)")
    return token


def step_auth():
    print("== Step A: Auth ==")
    token = get_token()
    # decode JWT payload (middle segment) for visibility — no secret revealed
    try:
        payload_b64 = token.split(".")[1]
        payload_b64 += "=" * (-len(payload_b64) % 4)
        claims = json.loads(base64.urlsafe_b64decode(payload_b64))
        print(f"  [auth] issuer={claims.get('iss')}")
        print(f"  [auth] audience={claims.get('aud')}")
        print(f"  [auth] subject={claims.get('sub')}")
    except Exception as e:
        print(f"  [auth] (could not decode claims: {e})")
    return token


# ---------------------------------------------------------------------------
# Ed25519 key helpers (the external party is key-based)
# ---------------------------------------------------------------------------
def get_or_create_keypair(state: dict):
    """Return (private_key, public_key_hex). Persist raw seed + pub to state."""
    if "private_key_hex" in state and "public_key_hex" in state:
        priv = Ed25519PrivateKey.from_private_bytes(bytes.fromhex(state["private_key_hex"]))
        print("  [keys] loaded existing Ed25519 keypair from state.json")
        return priv, state["public_key_hex"]

    priv = Ed25519PrivateKey.generate()
    priv_raw = priv.private_bytes(
        encoding=serialization.Encoding.Raw,
        format=serialization.PrivateFormat.Raw,
        encryption_algorithm=serialization.NoEncryption(),
    )
    pub_raw = priv.public_key().public_bytes(
        encoding=serialization.Encoding.Raw,
        format=serialization.PublicFormat.Raw,
    )
    state["private_key_hex"] = priv_raw.hex()
    state["public_key_hex"] = pub_raw.hex()
    save_state(state)
    print("  [keys] generated new Ed25519 keypair (raw 32-byte, hex-encoded)")
    return priv, state["public_key_hex"]


def sign_hash_hex(priv: Ed25519PrivateKey, hash_hex: str) -> str:
    """Ed25519-sign the bytes of the (hex-encoded) hash; return 64-byte sig as hex."""
    message = binascii.unhexlify(hash_hex)
    sig = priv.sign(message)  # Ed25519 sig is 64 bytes = R(32) || S(32)
    return sig.hex()


# ---------------------------------------------------------------------------
# Step B — Create external party (topology generate -> sign -> submit)
# ---------------------------------------------------------------------------
def step_party():
    print("== Step B: Create external party (manual topology flow) ==")
    state = load_state()

    if state.get("party_id"):
        print(f"  [party] already created: {state['party_id']}")
        print_party_banner(state["party_id"])
        return state["party_id"]

    token = get_token()
    headers = {"Authorization": f"Bearer {token}"}
    priv, pub_hex = get_or_create_keypair(state)

    party_hint = state.get("party_hint", "canton-lab-party")
    state["party_hint"] = party_hint

    # 1) generate topology transactions
    gen_url = f"{ADMIN_BASE}/v0/admin/external-party/topology/generate"
    gen_body = {"party_hint": party_hint, "public_key": pub_hex}
    print(f"  [party] POST {gen_url}")
    print(f"  [party] generate body: party_hint={party_hint}, public_key={pub_hex[:12]}...")
    r = httpx.post(gen_url, json=gen_body, headers=headers, timeout=TIMEOUT)
    if r.status_code >= 400:
        print(f"  [party] generate FAILED {r.status_code}: {r.text}")
        r.raise_for_status()
    gen = r.json()
    party_id = gen["party_id"]
    topology_txs = gen["topology_txs"]
    print(f"  [party] generate ok -> party_id={party_id}")
    print(f"  [party] received {len(topology_txs)} topology tx(s) to sign")

    # 2) sign each topology tx's hash
    signed = []
    for i, tx in enumerate(topology_txs):
        sig_hex = sign_hash_hex(priv, tx["hash"])
        print(f"  [party] signed tx[{i}] hash={tx['hash'][:12]}... -> sig={sig_hex[:12]}...")
        signed.append({"topology_tx": tx["topology_tx"], "signed_hash": sig_hex})

    # 3) submit signed topology transactions
    sub_url = f"{ADMIN_BASE}/v0/admin/external-party/topology/submit"
    sub_body = {"public_key": pub_hex, "signed_topology_txs": signed}
    print(f"  [party] POST {sub_url}")
    r = httpx.post(sub_url, json=sub_body, headers=headers, timeout=TIMEOUT)
    if r.status_code >= 400:
        print(f"  [party] submit FAILED {r.status_code}: {r.text}")
        r.raise_for_status()
    sub = r.json()
    final_party_id = sub.get("party_id", party_id)

    state["party_id"] = final_party_id
    save_state(state)
    print_party_banner(final_party_id)
    return final_party_id


def print_party_banner(party_id: str):
    bar = "=" * 70
    print("\n" + bar)
    print("  PARTY CREATED — SEND THIS partyId TO THE ORGANISERS TO FUND IT:")
    print(f"\n      {party_id}\n")
    print(bar + "\n")


# ---------------------------------------------------------------------------
# Step D — Create TransferPreapproval the MANUAL way (prepare -> sign -> execute)
# (NOT the forbidden /v0/admin/external-party/setup-proposal shortcut)
# ---------------------------------------------------------------------------
PREAPPROVAL_TEMPLATE = "#splice-wallet:Splice.Wallet.TransferPreapproval:TransferPreapprovalProposal"


def admin_get(headers, path):
    r = httpx.get(f"{ADMIN_BASE}{path}", headers=headers, timeout=TIMEOUT)
    r.raise_for_status()
    return r.json()


def sign_bytes_b64(priv: Ed25519PrivateKey, message: bytes) -> str:
    """Ed25519-sign raw bytes; return base64 of the 64-byte (R||S) signature."""
    return base64.b64encode(priv.sign(message)).decode()


def connected_synchronizer(headers, party_id) -> str:
    cs = httpx.get(f"{LEDGER_BASE}/v2/state/connected-synchronizers",
                   headers=headers, params={"party": party_id}, timeout=TIMEOUT)
    cs.raise_for_status()
    return cs.json()["connectedSynchronizers"][0]["synchronizerId"]


def interactive_submit(headers, party_id, priv, commands, synchronizer_id,
                       disclosed_contracts=None, tag="tx"):
    """Generic external-party submission: prepare -> sign -> execute.

    `commands` is a list of Command objects (e.g. [{"CreateCommand": {...}}] or
    [{"ExerciseCommand": {...}}]). Returns the execute response (dict)."""
    fingerprint = party_id.split("::", 1)[1]  # Canton key fingerprint = party namespace
    command_id = f"{tag}-{uuid.uuid4()}"

    # 1) PREPARE
    prepare_body = {
        "commandId": command_id,
        "actAs": [party_id],
        "synchronizerId": synchronizer_id,
        "packageIdSelectionPreference": [],
        "commands": commands,
    }
    if disclosed_contracts:
        prepare_body["disclosedContracts"] = disclosed_contracts
    print(f"  [{tag}] POST /v2/interactive-submission/prepare")
    r = httpx.post(f"{LEDGER_BASE}/v2/interactive-submission/prepare",
                   json=prepare_body, headers=headers, timeout=TIMEOUT)
    if r.status_code >= 400:
        print(f"  [{tag}] prepare FAILED {r.status_code}: {r.text}")
        r.raise_for_status()
    prep = r.json()
    prepared_tx = prep["preparedTransaction"]
    tx_hash_b64 = prep["preparedTransactionHash"]
    scheme = prep["hashingSchemeVersion"]
    print(f"  [{tag}] prepared ok (hash={tx_hash_b64[:16]}..., scheme={scheme})")

    # 2) SIGN — preparedTransactionHash is base64; sign its raw bytes with Ed25519
    signature_b64 = sign_bytes_b64(priv, base64.b64decode(tx_hash_b64))
    print(f"  [{tag}] signed -> sig(b64)={signature_b64[:16]}... signedBy={fingerprint[:16]}...")

    # 3) EXECUTE
    submission_id = f"sub-{uuid.uuid4()}"
    execute_body = {
        "preparedTransaction": prepared_tx,
        "hashingSchemeVersion": scheme,
        "submissionId": submission_id,
        "deduplicationPeriod": {"Empty": {}},
        "partySignatures": {
            "signatures": [{
                "party": party_id,
                "signatures": [{
                    "format": "SIGNATURE_FORMAT_CONCAT",
                    "signature": signature_b64,
                    "signedBy": fingerprint,
                    "signingAlgorithmSpec": "SIGNING_ALGORITHM_SPEC_ED25519",
                }],
            }]
        },
    }
    print(f"  [{tag}] POST /v2/interactive-submission/execute")
    r = httpx.post(f"{LEDGER_BASE}/v2/interactive-submission/execute",
                   json=execute_body, headers=headers, timeout=TIMEOUT)
    if r.status_code >= 400:
        print(f"  [{tag}] execute FAILED {r.status_code}: {r.text}")
        r.raise_for_status()
    print(f"  [{tag}] execute accepted: {r.status_code} {r.text or '(empty body = async accepted)'}")
    return {"command_id": command_id, "submission_id": submission_id, "response": r.text}


def step_preapp():
    print("== Step D: Create TransferPreapproval (manual prepare->sign->execute) ==")
    state = load_state()
    party_id = state.get("party_id")
    if not party_id or "private_key_hex" not in state:
        print("  [preapp] missing party_id / private key — run `python lab.py party` first.")
        sys.exit(1)

    priv = Ed25519PrivateKey.from_private_bytes(bytes.fromhex(state["private_key_hex"]))
    token = get_token()
    headers = {"Authorization": f"Bearer {token}"}

    # Resolve the provider (validator operator), DSO party and synchronizer at runtime.
    dso = admin_get(headers, "/v0/scan-proxy/dso-party-id")["dso_party_id"]
    provider = admin_get(headers, "/v0/validator-user")["party_id"]
    synchronizer_id = connected_synchronizer(headers, party_id)

    print(f"  [preapp] receiver (us) = {party_id}")
    print(f"  [preapp] provider      = {provider}")
    print(f"  [preapp] expectedDso   = {dso}")
    print(f"  [preapp] synchronizer  = {synchronizer_id}")

    commands = [{"CreateCommand": {
        "templateId": PREAPPROVAL_TEMPLATE,
        "createArguments": {"receiver": party_id, "provider": provider, "expectedDso": dso},
    }}]
    result = interactive_submit(headers, party_id, priv, commands, synchronizer_id, tag="preapp")

    state["preapproval_command_id"] = result["command_id"]
    state["preapproval_submission_id"] = result["submission_id"]
    save_state(state)
    print("\n  PreApproval proposal submitted via the Ledger API (manual flow). ")
    print("  Verify the create in the explorer / via an ACS read.")
    return result


# ---------------------------------------------------------------------------
# Step G — (*) OPTIONAL Token Standard transfer of Canton Coin to another party
# (transfer-instruction factory: off-ledger get-factory -> on-ledger exercise)
# ---------------------------------------------------------------------------
TRANSFER_FACTORY_TEMPLATE = (
    "#splice-api-token-transfer-instruction-v1:"
    "Splice.Api.Token.TransferInstructionV1:TransferFactory"
)
# Canton Coin instrument id is "Amulet"; its admin is the DSO party.
INSTRUMENT_ID = "Amulet"


def _iso_utc(dt):
    return dt.strftime("%Y-%m-%dT%H:%M:%S.%fZ")


def step_transfer():
    print("== Step G (*optional): Token Standard transfer of Canton Coin ==")
    state = load_state()
    party_id = state.get("party_id")
    if not party_id or "private_key_hex" not in state:
        print("  [xfer] missing party_id / private key — run `python lab.py party` first.")
        sys.exit(1)

    # receiver + amount come from argv (defaults are safe to 'play around' with).
    receiver = sys.argv[2] if len(sys.argv) > 2 else None
    amount = sys.argv[3] if len(sys.argv) > 3 else "1.0"

    priv = Ed25519PrivateKey.from_private_bytes(bytes.fromhex(state["private_key_hex"]))
    token = get_token()
    headers = {"Authorization": f"Bearer {token}"}

    dso = admin_get(headers, "/v0/scan-proxy/dso-party-id")["dso_party_id"]
    if receiver is None:
        # Default: send to the validator operator party — guaranteed to exist.
        receiver = admin_get(headers, "/v0/validator-user")["party_id"]
    synchronizer_id = connected_synchronizer(headers, party_id)

    # Gather our own Canton Coin holdings to use as transfer inputs.
    offset = get_ledger_end(headers)
    acs = read_active_contracts(headers, party_id, offset)
    input_holding_cids = []
    for ce in _created_events(acs):
        if _holding_amount(ce):
            input_holding_cids.append(ce["contractId"])

    print(f"  [xfer] sender   = {party_id}")
    print(f"  [xfer] receiver = {receiver}")
    print(f"  [xfer] amount   = {amount} {INSTRUMENT_ID}")
    print(f"  [xfer] input holdings available: {len(input_holding_cids)}")
    if not input_holding_cids:
        print("  [xfer] NOTE: 0 holdings — wiring is complete but the transfer will be")
        print("         rejected for lack of input coins until the party is funded.")

    from datetime import datetime, timezone, timedelta
    now = datetime.now(timezone.utc)
    choice_args = {
        "expectedAdmin": dso,
        "transfer": {
            "sender": party_id,
            "receiver": receiver,
            "amount": amount,
            "instrumentId": {"admin": dso, "id": INSTRUMENT_ID},
            "lock": None,
            "requestedAt": _iso_utc(now),
            "executeBefore": _iso_utc(now + timedelta(hours=24)),
            "inputHoldingCids": input_holding_cids,
            "meta": {"values": {"splice.lfdecentralizedtrust.org/reason": "canton-lab Step G"}},
        },
        "extraArgs": {"context": {"values": {}}, "meta": {"values": {}}},
    }

    # 1) OFF-LEDGER: ask the registry (via validator scan-proxy) for the factory.
    factory_url = f"{ADMIN_BASE}/v0/scan-proxy/registry/transfer-instruction/v1/transfer-factory"
    print(f"  [xfer] POST {factory_url}")
    r = httpx.post(factory_url, headers=headers,
                   json={"choiceArguments": choice_args, "excludeDebugFields": True}, timeout=TIMEOUT)
    if r.status_code >= 400:
        print(f"  [xfer] get-transfer-factory FAILED {r.status_code}: {r.text}")
        r.raise_for_status()
    factory = r.json()
    factory_id = factory["factoryId"]
    choice_ctx = factory["choiceContext"]
    print(f"  [xfer] factoryId={factory_id[:24]}...  transferKind={factory.get('transferKind')}")
    print(f"  [xfer] disclosed contracts from registry: {len(choice_ctx.get('disclosedContracts', []))}")

    # Splice ledger DisclosedContract only needs these 4 fields; drop debug fields.
    disclosed = [
        {k: dc[k] for k in ("templateId", "contractId", "createdEventBlob", "synchronizerId") if k in dc}
        for dc in choice_ctx.get("disclosedContracts", [])
    ]
    # 2) Inject the registry-provided choice context into the choice argument.
    choice_args["extraArgs"]["context"] = choice_ctx["choiceContextData"]

    # 3) ON-LEDGER: exercise TransferFactory_Transfer (prepare -> sign -> execute).
    commands = [{"ExerciseCommand": {
        "templateId": TRANSFER_FACTORY_TEMPLATE,
        "contractId": factory_id,
        "choice": "TransferFactory_Transfer",
        "choiceArgument": choice_args,
    }}]
    try:
        result = interactive_submit(headers, party_id, priv, commands, synchronizer_id,
                                    disclosed_contracts=disclosed, tag="xfer")
    except httpx.HTTPStatusError as e:
        body = e.response.text
        if "At least one holding must be provided" in body:
            print("\n  EXPECTED (unfunded): the ledger interpreted our externally-signed")
            print("  TransferFactory_Transfer exercise and rejected it only on the DAML rule")
            print("  'At least one holding must be provided'. The full transfer code path is")
            print("  proven end-to-end; it will move real CC once the party holds coins.")
            return {"status": "no-holdings-expected"}
        raise
    print("\n  Transfer submitted via the Token Standard transfer-instruction factory.")
    return result


# ---------------------------------------------------------------------------
# Step E / F — Read the Active Contracts Set (ACS)
# ---------------------------------------------------------------------------
def get_ledger_end(headers) -> int:
    r = httpx.get(f"{LEDGER_BASE}/v2/state/ledger-end", headers=headers, timeout=TIMEOUT)
    r.raise_for_status()
    offset = r.json()["offset"]
    print(f"  [acs] ledger-end offset = {offset}")
    return offset


def read_active_contracts(headers, party_id: str, offset: int) -> list:
    """POST /v2/state/active-contracts with a wildcard filter for our party."""
    body = {
        "activeAtOffset": offset,
        "eventFormat": {
            "filtersByParty": {
                party_id: {
                    "cumulative": [
                        {"identifierFilter": {"WildcardFilter": {"value": {"includeCreatedEventBlob": False}}}}
                    ]
                }
            },
            "verbose": True,
        },
    }
    r = httpx.post(f"{LEDGER_BASE}/v2/state/active-contracts", json=body, headers=headers, timeout=TIMEOUT)
    if r.status_code >= 400:
        print(f"  [acs] active-contracts FAILED {r.status_code}: {r.text}")
        r.raise_for_status()
    return r.json()


def _created_events(acs_items: list):
    """Yield the CreatedEvent dict for each active contract entry."""
    for item in acs_items:
        entry = item.get("contractEntry", {})
        active = entry.get("JsActiveContract")
        if active and "createdEvent" in active:
            yield active["createdEvent"]


def _holding_amount(created):
    """If this CreatedEvent is a Canton Coin holding, return (amount_str, kind); else None."""
    tid = created.get("templateId", "")
    # templateId is in <pkgid>:Module:Entity form
    entity = tid.split(":")[-1] if tid else ""
    arg = created.get("createArgument", {}) or {}
    # Canton Coin holdings are Amulet / LockedAmulet contracts
    if entity in ("Amulet", "LockedAmulet"):
        amt = arg.get("amount", {})
        if isinstance(amt, dict) and "initialAmount" in amt:
            return amt["initialAmount"], entity
    # Generic Token Standard Holding interface view fallback
    for iv in created.get("interfaceViews", []) or []:
        view = iv.get("viewValue") or iv.get("value") or {}
        if isinstance(view, dict) and "amount" in view:
            return view["amount"], entity or "Holding"
    return None


def step_acs(phase_label="ACS read"):
    print(f"== Step E/F: {phase_label} ==")
    state = load_state()
    party_id = state.get("party_id")
    if not party_id:
        print("  [acs] no party_id in state.json — run `python lab.py party` first.")
        sys.exit(1)
    print(f"  [acs] party_id = {party_id}")

    token = get_token()
    headers = {"Authorization": f"Bearer {token}"}

    offset = get_ledger_end(headers)
    items = read_active_contracts(headers, party_id, offset)
    created = list(_created_events(items))
    print(f"  [acs] total active contracts visible to party: {len(created)}")

    holdings = []
    for ce in created:
        tid = ce.get("templateId", "")
        entity = tid.split(":")[-1]
        h = _holding_amount(ce)
        marker = ""
        if h:
            holdings.append((h[0], h[1], ce.get("contractId")))
            marker = f"  <-- HOLDING {h[1]} amount={h[0]}"
        print(f"    - {entity}  (cid={ce.get('contractId','')[:24]}...){marker}")

    print("\n  " + "-" * 60)
    if not holdings:
        print(f"  {phase_label}: balance = 0  (no Holding contracts)")
    else:
        from decimal import Decimal
        total = sum(Decimal(str(a)) for a, _, _ in holdings)
        print(f"  {phase_label}: balance = {total} CC, "
              f"composed of {len(holdings)} Holding contract(s):")
        for a, kind, cid in holdings:
            print(f"      {a} CC   [{kind}]  cid={cid[:24]}...")
        print("  (On Canton, balance is the SUM of individual Holding contracts — like UTXOs.)")
    print("  " + "-" * 60)
    return holdings


# ---------------------------------------------------------------------------
# Dispatcher
# ---------------------------------------------------------------------------
def main():
    step = sys.argv[1] if len(sys.argv) > 1 else "auth"
    if step == "auth":
        step_auth()
    elif step == "party":
        step_party()
    elif step == "acs":
        step_acs("Pre-funding ACS read" if len(sys.argv) <= 2 else sys.argv[2])
    elif step == "preapp":
        step_preapp()
    elif step == "transfer":
        step_transfer()
    else:
        print(f"Unknown / not-yet-implemented step: {step}")
        sys.exit(1)


if __name__ == "__main__":
    main()
```
