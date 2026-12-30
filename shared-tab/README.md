# Tabwise

Tabwise is a lightweight, mobile-first shared record for two people. It keeps a running total of amounts added, payments recorded, and the remaining balance. A random share-link token acts as access; no account or app installation is required.

## MVP features
- Create a tab with two participant labels, currency, starting amount, and optional due date.
- Share one URL with the other person.
- Append amounts and self-reported payment entries.
- Calculate the outstanding balance and show a timestamped activity history.
- Refresh every 20 seconds so both sides see new entries.
- Print or save a record as PDF from the browser.
- Delete a tab and its entries through its share link.

## Important limitations
- Tabwise does not send, receive, hold, or verify money.
- Entries are self-reported by anyone with the share link. They are not proof of identity, payment, delivery, or a legal debt agreement.
- The share URL is a bearer key. Anyone who receives it can view the tab and append records. Do not post it publicly or include bank details, passwords, identity numbers, or other sensitive information.
- A lost or forwarded link cannot currently be recovered or revoked without deleting the tab.
- This first version is a shared two-person ledger, not full accounting, invoicing, collections, or group-expense software.

## Architecture
- Static HTML hosted on Render.
- Supabase Postgres Data API.
- Public anon key is used alongside RLS policies requiring the per-tab random UUID in the x-sharetab-token request header.
- Dedicated tables: public.shared_tabs and public.shared_tab_entries. Existing VYBORA and Dream Wi-Fi tables were not modified.

## Render configuration
- Repository: mjnr0477/Letify
- Branch: idea/shared-tab-mvp
- Root directory: shared-tab
- Build command: echo "Static site ready"
- Publish directory: public

## Manual acceptance checks
1. Create a tab and confirm the first amount appears.
2. Open the generated link in a second browser or device and confirm it shows the same balance.
3. Add an amount in one browser; confirm the second sees it after refresh.
4. Record a payment and confirm the outstanding amount decreases.
5. Change one character in the share token and confirm the tab cannot be read.
6. Confirm the app rejects a payment greater than the current balance.
