# SecurityOps — Lighthouse delegation for the Power BI refresh identity

`OS_SecurityOps` refreshes by querying every managed Sentinel workspace listed in
the model's `TenantRegistry` and unioning the results. The unattended refresh runs
as the service account **`svc-pbi-sentinel@onesource.tech`**, which is a member of
the OneSource security group **`OS-Sentinel-Readers`** (`7a57368d-0b62-4b0c-b9c0-0050af871f41`).

For the refresh to read a **member** tenant's workspace (a different Azure AD tenant,
reached via Azure Lighthouse), that group must be **delegated Log Analytics Reader**
on the member subscription. The central OneSource workspace (`OS-Sentinel-0`) is
same-tenant and is granted directly — no Lighthouse needed there.

## Deploy per member tenant

`add-sentinel-readers.json` is an **additive** subscription-scope deployment. It does
not modify or remove any existing Lighthouse delegation.

**Who can run it:** an identity with **Owner** on the target (customer) subscription,
signed in to the **customer tenant**. OneSource's existing Lighthouse access
(Contributor) is *not* sufficient to create a new delegation — that is by design.

```bash
# Sign in to the CUSTOMER tenant as an Owner of the target subscription, e.g.:
az login --tenant <customer-tenant-id>
az account set --subscription <customer-subscription-id>

az deployment sub create \
  --name add-sentinel-readers \
  --location eastus \
  --template-file add-sentinel-readers.json
```

Propagation takes a few minutes. Verify from the OneSource side:

```bash
az monitor log-analytics query \
  --workspace <member-workspace-guid> \
  --analytics-query "SecurityAlert | take 1" -o table
```

## Known member tenants

| Workspace | Customer tenant | Subscription | Status |
|---|---|---|---|
| `FWW-Sentinel-0` | `84f8cb72-1c64-4479-a313-3dfd99bb217f` | `dbb769af-50cb-4d0a-bf54-ca43e2b26539` | Sentinel Readers + Managed Services, both live |
| `OMS-Sentinel` (Ocean Marine Services, workspace id `9cf7e986-7449-4120-959f-a0bc0c101b61`) | `f24c639b-2b5e-46d0-a00a-0082b2a7ad8f` | `befd4e4e-1c39-4d23-877f-3f135a75a278` | Sentinel Readers (earlier) + Managed Services (2026-11-21) |
| `Cobalt-Sentinel` (Cobalt Engineering, workspace id `9288c7c8-1411-44e2-952c-95879bfe2381`) | `3aaabca4-e6bf-4976-8f5a-9da7c8b4b784` | `8a271820-b2db-48c8-8df3-2b16aa3df93b` (CSP sub XSP97438…) | Sentinel Readers (earlier) + Managed Services (2026-11-21) |
| `SOSS-Sentinel` (Sophia Oilfield Supply Services, workspace id `4f76565d-2a56-49a9-b7e1-697a1a1839e1`, created 2026-12-18) | `1b96b9af-65fc-4a50-81e6-54c274f025fb` | `3b425d66-b72a-47ba-9c7c-dde4d511e860` (CSP "Azure subscription 1") | Sentinel Readers + Managed Services (2026-12-18) |
| `BayOil-Sentinel` (Bay Oil Co., workspace id `f9a791d7-3546-4129-912e-3c9b80b87fca`, created 2026-12-19) | `e01fc6ba-c53e-406e-9b9a-661bbcb34617` | `1f30410d-b02a-472d-adc8-d1e2b4021993` (CSP) | Sentinel Readers + Managed Services (2026-12-19) |

Add a row here whenever a new client workspace is added to `TenantRegistry`.

## Engineer access: `add-managed-services.json`

Second template, same deploy steps. It copies FW Walton's **oneSource MSP — Managed Services** offer:
Antonio Rodriguez and Alexander Eekhout get Contributor, Microsoft Sentinel Contributor and Monitoring Reader on
the customer subscription, so incidents can be worked from the OneSource `az` login. To add or remove engineers,
edit `authorizations` and redeploy (same offer name = same registration).

Signing in to a customer tenant without disturbing the OneSource login: use a separate profile, e.g.
`AZURE_CONFIG_DIR=~/.azure-<client> az login --tenant <client>.onmicrosoft.com --use-device-code`.
