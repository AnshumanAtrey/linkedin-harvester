---
name: linkedin-harvester
description: "Use when the user wants to find the LinkedIn profile behind an email. Runs the LinkedIn Profile Finder - Email to LinkedIn URL Lookup Apify actor through its MCP server: confirm the inputs, make one run, then fetch and show every row."
---

# LinkedIn Profile Finder - Email to LinkedIn URL Lookup

Find a LinkedIn profile from an email. Bulk email to LinkedIn lookup with a confidence score per match, no LinkedIn login. For sales and recruiting.

Follow this plan. It is the README prompt, in the user's words:

> Find the LinkedIn profile behind an email with LinkedIn Profile Finder (anshumanatrey/linkedin-harvester).
> 1. Ask me for the email addresses, and confirm the list.
> 2. Run ONE lookup with all the emails together. No test runs, no repeats.
> 3. Fetch every result the run returns and show them all: for each email, the LinkedIn URL, name, headline and how sure the match is.

## Using the tool

- The `linkedin-harvester` MCP server (`https://mcp.apify.com?tools=anshumanatrey/linkedin-harvester`) runs the Apify actor `anshumanatrey/linkedin-harvester`. The first call asks the user to sign in to Apify; runs bill to their account.
- A run returns a dataset ID and an item count. Fetch the rows with the dataset tool using a `limit` equal to the item count (page with `offset` past 100). The server suggests 20, but the user pays for every row, so show them all.
- Make one run with every input together; do not start test runs or one run per item.
- Price: Pay per event.
- No Apify account yet: https://apify.com/anshumanatrey/linkedin-harvester?fpr=free-access (Try for free: $5 of free usage every month, no card).
