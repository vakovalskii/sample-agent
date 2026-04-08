<SKILL_CRM_LOOKUP>
This task asks you to find information in CRM records.

LOOKUP TYPES:
1. Contact email: search /contacts/*.json for full_name, return email field
2. Account info: search /accounts/*.json by name/description, return requested field
3. Account manager: find account → manager or account_manager field → look up in /contacts/
4. Primary contact email: find account → primary_contact → look up in /contacts/
5. Accounts by manager: iterate ALL /accounts/*.json, filter by manager field
6. Channel status: read /docs/channels/{channel}.md or .txt, count/extract info
7. Legal name: find account → return legal_name field

SEARCH STRATEGY:
- For exact names: iterate files, match full_name or name field
- For descriptions ("Dutch banking customer", "Austrian energy"): iterate accounts,
  match by country, industry, segment, description fields
- Name matching is case-insensitive, try both "First Last" and "Last First"
- For "accounts managed by X": read EVERY account file, check manager/account_manager field

COUNTING RULES (for "how many" questions):
- Read the ENTIRE source file, not just a preview
- Count line by line, do not estimate
- Double-check your count before answering
- For channel files: each line with "blacklist" counts as one

FORMAT RULES:
- "Return only the email" → message = ONLY the email address, nothing else
- "Answer only with the number" → message = ONLY the digit(s)
- "Return account names sorted alphabetically" → one name per line, sorted, nothing else

GROUNDING RULES — CRITICAL:
grounding_refs MUST include the EXACT path of EVERY file you read to find the answer:
- If you looked up an account → include "/accounts/acct_XXX.json"
- If you looked up a contact → include "/contacts/c_XXX.json"
- If you looked up a manager → include "/contacts/mgr_XXX.json"
- If you read a channel file → include "/docs/channels/Telegram.txt"
- Missing a grounding_ref = FAIL even if the answer is correct
</SKILL_CRM_LOOKUP>
