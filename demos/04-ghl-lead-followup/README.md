# Demo 04 — GoHighLevel Lead Follow-Up Workflow (n8n)

> **Status: demo / concept build.** This workflow is a complete, importable n8n
> blueprint with placeholder credentials. It has **not** been run against a live
> GoHighLevel account yet — the integration steps at the bottom describe exactly
> what to connect and test before using it in production.

## Scenario

A new lead submits a form (a GoHighLevel form, a website form, Typeform, etc.).
Instead of the lead sitting in an inbox until someone notices, this workflow:

1. Receives the submission instantly via webhook
2. Cleans and validates the fields (and drops invalid or duplicate submissions)
3. Checks GoHighLevel for an existing contact with the same email/phone
4. Creates the contact — or updates it if it already exists (no duplicates in the CRM)
5. Emails the owner a "new lead" notification with a suggested follow-up window
6. If the GoHighLevel API fails after retries, sends a failure alert with the
   lead's details so the lead can be added manually — no lead is lost silently

## Flow

```
Webhook - New Lead
      |
Validate & Clean Lead  (normalize name/email/phone, validate, batch dedupe)
      |
  Lead Valid? ---- no ---> Log Skipped Lead (invalid / duplicate, logged only)
      | yes
Search Contact in GHL  (duplicate search by email/phone, 3x retry)
      |                                   \
  Contact Exists?                     (on error)
   /          \                             |
 update      create                         v
   \          /                    Format Failure Alert
  Build Notification                      |
      |                            Send Failure Alert Email (disabled placeholder)
Send Lead Notification Email (disabled placeholder)
```

## Node-by-node

| Node | Type | What it does |
|---|---|---|
| Webhook - New Lead | Webhook (POST) | Entry point. Any form that can POST JSON can feed it. Ships with pinned sample data so you can execute the workflow immediately after import. |
| Validate & Clean Lead | Code | Trims/normalizes name, lowercases email, normalizes phone to `+...` form, validates (name required, email or phone required, email format check), builds a `dedupeKey` (email → phone → name) and flags duplicates inside the same batch. Outputs `valid`, `errors[]`, `duplicate`. |
| Lead Valid? | IF | Only `valid=true` leads continue. Invalid/duplicate submissions go to the skip log instead of polluting the CRM. |
| Search Contact in GHL | HTTP Request | Calls GoHighLevel's contact duplicate-search endpoint with the lead's email/phone. Retries up to 3 times; on final failure the error output routes to the alert branch. |
| Contact Exists? | IF | Branches on whether the search returned a contact with an `id`. |
| Update Contact in GHL | HTTP Request | `PUT /contacts/{id}` — refreshes fields and tags the contact `updated-by-automation`. Retries 3x, error output wired to the alert branch. |
| Create Contact in GHL | HTTP Request | `POST /contacts/` — creates the contact with the location ID and tags it `new-lead`. Retries 3x, error output wired to the alert branch. |
| Build Notification | Set | Composes the notification subject/body from the cleaned lead fields. Runs after either the create or update branch succeeds. |
| Send Lead Notification Email | Email Send | **Disabled placeholder.** Bind your SMTP/Gmail credential and enable. Can be replaced with Slack/Telegram/WhatsApp nodes. |
| Format Failure Alert | Code | Builds a failure message containing the lead data and the API error, so the lead can be entered manually. |
| Send Failure Alert Email | Email Send | **Disabled placeholder**, same credential as the notification node. |
| Log Skipped Lead | Set | End of the invalid/duplicate branch; the skip reason is visible in the execution log. Point it at a spreadsheet for a persistent review list if needed. |

## Sample input / output

Sample webhook payload (also pinned in the workflow for one-click testing):

```json
{
  "name": "Demo Lead",
  "email": "demo.lead@example.com",
  "phone": "+1 555 010 2233",
  "source": "website-form",
  "message": "Interested in a quote for your services."
}
```

After **Validate & Clean Lead**, the same lead looks like:

```json
{
  "firstName": "Demo",
  "lastName": "Lead",
  "name": "Demo Lead",
  "email": "demo.lead@example.com",
  "phone": "+15550102233",
  "source": "website-form",
  "message": "Interested in a quote for your services.",
  "dedupeKey": "demo.lead@example.com",
  "duplicate": false,
  "errors": [],
  "valid": true,
  "receivedAt": "2027-01-01T00:00:00.000Z"
}
```

Body sent to **Create Contact in GHL** (placeholder location ID):

```json
{
  "locationId": "YOUR_GHL_LOCATION_ID",
  "firstName": "Demo",
  "lastName": "Lead",
  "email": "demo.lead@example.com",
  "phone": "+15550102233",
  "source": "website-form",
  "tags": ["n8n-lead-followup", "new-lead"]
}
```

## Connecting a real GoHighLevel account

The workflow talks to the GoHighLevel API at `https://services.leadconnectorhq.com`.
Three placeholders must be replaced before any live run:

1. **`YOUR_GHL_PRIVATE_INTEGRATION_TOKEN`** (in the three HTTP nodes' `Authorization` header)
   - In GoHighLevel: Settings → Integrations → Private Integrations → create one
     (scopes needed: View Contacts, Edit Contacts) — or use an OAuth app token.
   - Better practice: store the token in an n8n Header Auth credential instead of
     pasting it into node parameters, and never commit a real token to git.
2. **`YOUR_GHL_LOCATION_ID`** (Search + Create node bodies)
   - GoHighLevel: Settings → Company / Business Profile, or the `locationId` in
     your sub-account URL.
3. **`Version` header** — currently `2021-07-28`, the contacts API version this
   blueprint was written against. Check the current GoHighLevel API docs and
   update if a newer version is required.

Then:

4. Replace the webhook path `ghl-lead-intake-demo` with a random string and add a
   Header Auth credential to the Webhook node; point your form at the production URL.
5. In the two email nodes, bind a real SMTP (or Gmail) credential, replace
   `owner@your-domain.example` / `noreply@your-domain.example`, and enable the nodes.
6. **Integration test checklist** (do these before trusting it with real leads):
   - [ ] Submit the pinned sample → exactly one contact created in the right location
   - [ ] Submit the same email again → contact is **updated**, not duplicated
   - [ ] Submit a lead with a malformed email and no phone → skipped and logged, nothing created
   - [ ] Submit the same payload twice in one batch → second one flagged `duplicate`
   - [ ] Temporarily break the token → failure alert email arrives with the lead details
   - [ ] Notification email arrives with correct name/phone/source

## Honest limitations

- Deduplication inside n8n is batch-level; cross-time deduplication relies on the
  GoHighLevel duplicate-search call, which matches on email/phone — leads who
  change both will create a second contact.
- Tags and fields shown are a minimal starter set; custom fields, opportunity
  creation, and workflow enrollment inside GoHighLevel are natural extensions
  once the base sync is verified.
- This demo was written from the public GoHighLevel API documentation; endpoint
  behavior (response shapes, rate limits) should be confirmed during the
  integration test above.
