# CLIA Certificate Renewal Sentinel

When does this US clinical laboratory's CLIA certificate expire, and is its renewal window open?

Under the Clinical Laboratory Improvement Amendments (42 U.S.C. 263a), no laboratory in the United States may examine human specimens unless a CLIA certificate is in effect for it. Each certificate (waiver, provider-performed microscopy, registration, compliance, accreditation) is valid for no more than two years. The regulation (42 CFR 493.37(f), 493.49(g) and 493.61(h)) asks for a renewal application 9 to 12 calendar months before expiration; current CMS guidance describes no application, but a fee invoice about 6 months before expiration and a renewed certificate about 1 month before, once the fees are paid.

For 1 to 10 CLIA numbers, this MCP server and HTTP API read the latest quarterly Provider of Services File for clinical laboratories (data.cms.gov) and return, for each laboratory:

- whether it is on file, the type of certificate, the termination code and its label;
- the effective and expiration dates on file, and the days left or past;
- whether the term on file is the standard two years;
- the renewal window written in the regulation (9 to 12 months before expiration), its status and the days left to open or close;
- the approximate CMS billing calendar, returned apart, and the texts that disagree (never merged);
- the current date in the laboratory's state;
- when the expiration date on file has passed after the cutoff of the quarterly file, the state `expiration_after_data_cutoff`: the service concludes nothing and points to the official CMS lookup, which is updated weekly.

Dates are never moved for a weekend or a holiday. No penalty amount is returned, only the legal references. No laboratory name, address or telephone number is read or returned.

<!-- genere:debut -->
## At a glance

- **MCP endpoint (streamable HTTP):** `https://clia.amacunia.fr/mcp`
- Service version: 0.1.3
- **Official MCP Registry:** `fr.amacunia/clia-laboratory-certificate-expiration-renewal`
- **Free sample:** https://clia.amacunia.fr/v1/exemple
- **Docs for agents:** https://clia.amacunia.fr/llms.txt and https://clia.amacunia.fr/openapi.json
- Paid with the [x402](https://x402.org) protocol, USDC on Base. No account, no API key, no subscription.

## Tools

1 paid tool, 1 free tool.

| Tool | Price | What it does |
|---|---|---|
| `clia_certificate_example` | free | Free sample: a real answer, same shape as clia_certificate_lookup. |
| `clia_certificate_lookup` | 0.01 USDC (x402) | Use this when you need to know whether a US clinical laboratory's CLIA certificate is close to expiring: for 1 to 10 CLIA numbers, the certificate type, the expiration date on file with CMS, the 9-to-12-month renewal window of 42 CFR part 493, the billing calendar CMS describes today, days left, and whether the quarterly file still covers that date. |

## Inputs

### `clia_certificate_lookup`

| Argument | Required | Description |
|---|---|---|
| `numbers` | yes | 1 to 10 CLIA numbers (two ASCII digits, the letter D, seven ASCII digits), comma-separated |
| `free_trial` | no | Set to true to ask for the free trial (3 calls per day per caller, shared with the web route, within a daily cap for the service). Without it, the tool asks for an x402 payment. |

## HTTP routes

Every route is paid with x402 (HTTP 402, then retry with the payment).

| Route | Price | What it returns |
|---|---|---|
| `GET /v1/clia-certificate` | 0.01 USDC | CLIA laboratory certificate: expiration and renewal window |

Free trial: 3 calls per day per caller with `free_trial=1` on `GET /v1/clia-certificate`.

## Connect

**Claude Code**

```bash
claude mcp add --transport http clia https://clia.amacunia.fr/mcp
```

**Claude Desktop / claude.ai:** Settings, Connectors, *Add custom connector*, URL `https://clia.amacunia.fr/mcp`.

**Cursor** (`~/.cursor/mcp.json`)

```json
{ "mcpServers": { "clia": { "url": "https://clia.amacunia.fr/mcp" } } }
```

**VS Code** (`.vscode/mcp.json`)

```json
{ "servers": { "clia": { "type": "http", "url": "https://clia.amacunia.fr/mcp" } } }
```

## Paying with x402

The paid tools follow the x402 MCP convention: the first call returns the payment requirements (scheme `exact`, network Base `eip155:8453`, asset USDC); the client signs a payment, puts it in the request `_meta` under `x402/payment`, and calls again. The payment is settled only if the tool succeeds.

A minimal Python client is in [`examples/pay_mcp.py`](examples/pay_mcp.py):

```bash
PAYER_PRIVATE_KEY=... X402_NETWORK=eip155:8453 python examples/pay_mcp.py https://clia.amacunia.fr/mcp clia_certificate_lookup '{"numbers": "01D0726657"}'
```
<!-- genere:fin -->

## Data

Provider of Services File - Clinical Laboratories, published every quarter by the Centers for Medicare & Medicaid Services on data.cms.gov. U.S. Government work (17 U.S.C. 105), as declared by the catalogue (https://www.usa.gov/government-works). Source: CMS, Provider of Services File - Clinical Laboratories. Only six fields are read: CLIA number, state, termination code, certificate type, expiration or termination date, effective date.

## Disclaimer

Information only, not legal advice; it does not replace an attorney. Not a consumer report under the FCRA. Not affiliated with or endorsed by the Centers for Medicare & Medicaid Services (CMS), the U.S. Department of Health and Human Services or any U.S. government agency. The file is quarterly: a certificate renewed after its cutoff does not show, and the official CMS records are authoritative. Terms of use: https://clia.amacunia.fr/terms. Contact: contact@amacunia.fr
