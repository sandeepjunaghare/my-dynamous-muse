---
name: crm-event-roster
description: Turns a networking event's HubSpot notes (a trade show, club meeting, forum or conference) into a draft `lpe cadence adopt` roster in ~/lpe, runs the dry-run, and stops before apply. Reads HubSpot only. Use when the user wants to "make a roster for the <event>", "adopt the <event> contacts", "put the event contacts in the cadence", "event to roster", or "follow up the people from <event>", or invokes /crm-event-roster, even if they don't say "roster". Do NOT use to apply a roster, to log notes, or to fix records in HubSpot.
argument-hint: <event name> [<event date YYYY-MM-DD>]
---

# Event → cadence roster

Event notes are captured thoroughly in HubSpot, but none of them reach the cadence, so M5 can't see the follow-ups
(opportunity scan, 2026-11-29). This skill closes that gap. It finds the event's notes, works out who was
actually engaged, and writes `~/lpe/adopt-YYYY-MM-<event-slug>.toml`. Then it runs the dry-run and hands over a
clean roster for the human to apply.

**Event:** $ARGUMENTS

## Ground rules

- **Read HubSpot only.** Use the HubSpot connector's search and get tools. Never use a `manage_*` tool:
  merges, missing contacts and corrections go on a checklist for the human. Only `lpe` writes to HubSpot, and
  `apply` is the human's step, never this skill's.
- **Never invent an id.** Every `contact` and `company` id comes from a tool result in this run.
- **Match people by association, not by name.** Two contacts can share a name (the trade-show roster had two Justin
  Clarks), so tie a note to a contact through HubSpot associations.
- **The house format** is `~/lpe/adopt-2026-11-tradeshow.toml`: a header comment, then `[[prospect]]` entries with a
  one-line `#` comment each. The field rules (`contact`, `action`, `start`, `company`) are on `RosterEntry` in
  `app/cadence/adoption.py`. Read both before writing.

## Workflow

1. **Pin the event.** Take the name and date from the arguments. If the date is missing, find it in the notes or
   ask once. Derive a slug (`energy-forum`, `dec`) and the target path. If that file already exists, ask before
   touching it. It may be a roster someone has already reviewed.

2. **Find the notes.** Search `NOTE` over a window running from the event day to about 7 days after it. Search
   on **`hs_timestamp` and `hs_createdate` separately**: event notes are often backdated to the event and entered
   days later (the DEC notes were dated 11-13 and created 11-16). Keep the notes that name the event. Follow-up
   notes ("Sent post-forum follow-up email…") belong too. Check `total` and page until you have every note.

3. **Resolve contacts and companies in one batch.** Search `CONTACT` (with `email`, `jobtitle`, `company`) and
   then `COMPANY` with `associatedWith: notes IN [all note ids]`. Don't search note by note. The batch can't say
   which note belongs to which contact, so run one `NOTE` search per contact (`associatedWith: contacts EQUAL`)
   to pin each person's notes. That costs one search per contact, not per note.

4. **Sort each person** into exactly one group, quoting the note text that put them there. Judge by what **the
   contact** said or did, never by what was sent to them. A follow-up email that went to everyone is not
   evidence of interest.
   - **Engaged:** a conversation with a next step, an ask, or interest stated in their own words. These get
     `action = "adopt"`.
   - **Lukewarm:** met, but no next step. Name them in the header comment ("left out, lukewarm").
   - **Partner, not a prospect:** a referral source, data vendor or adviser who won't buy (the Energy Forum's
     M&A advisory firm). A three-touch sales cadence is the wrong shape for them. List them in the header and
     leave them out.
   - **Listed, not met:** came from a program or brochure only, or a speaker you watched without talking to.
     Leave them out of the roster and summarize them as a count.
   - **Engaged, company only:** no contact record exists yet. List them in the header so the human can add one.
   - **Already in the cadence:** the dry-run reports these. Don't pre-filter them by guessing.

5. **Pick a company only when the dry-run asks.** Leave `company` out at first: the dry-run resolves each
   contact's only company itself, and it warns when a contact has none or several. For each warning, set
   `company` to the one whose domain matches the contact's email domain, and put the duplicate in that entry's
   comment with "merge in HubSpot". For a personal address (gmail, aol, att.net), use the company the event note
   sits on. A contact with no company at all keeps the warning, and the cadence tasks carry the contact only.

6. **Set `start` explicitly on every adopt entry.** Use `"1-call"` unless the user says otherwise. Notes count as
   done touches, so without a `start` the event note itself would be counted as touch one. A follow-up email
   already sent doesn't change this: the next touch is still a call.

7. **Write the draft** in the house format. The header must carry: `DRAFT`, today's date, the event, the warning
   that who-said-what comes from note text and should be checked on each timeline, both `lpe` commands, the
   lukewarm, partner and company-only lists. Then add one `[[prospect]]` per engaged contact, with a comment giving
   name, company, role and the quote.

8. **Dry-run until it's clean.** From the app root, with the sandbox disabled (`uv` needs it):
   `uv run lpe cadence adopt --roster ~/lpe/adopt-YYYY-MM-<slug>.toml --dry-run`.
   - A parse error comes back located as `prospect N.field`. Fix the entry and run again.
   - For a company warning, apply step 5 and run again.
   - If the run can't connect to the database, the dev Supabase is probably paused. Ask the human to unpause it,
     then retry. Don't work around it.

   Stop when it reports `failed 0` and no warnings, or when every warning that remains is one only the human can
   resolve.

9. **Hand over. Do not apply.** Report:
   - the counts from the dry-run;
   - one line per adopted contact (name, company, the quote);
   - the lukewarm, partner and company-only lists;
   - the **open hand tasks** the dry-run lists under each contact (e.g. "Follow up: … coffee"). Applying creates
     cadence tasks next to them, so they must be closed after apply or the work is tracked twice. If a hand task
     is more specific than a call (a pending coffee ask), say so: the human may prefer to wait before applying;
   - a hand checklist for HubSpot: close those hand tasks, merge duplicates, add missing contacts, verify misread
     emails;
   - the apply command for the human to run (`uv run lpe cadence adopt --roster <file>`), noting that a Monday
     morning gives a clean start.

   Offer to log the roster in `_tasks/todo.md`.

## Resources

- `~/lpe/adopt-2026-11-tradeshow.toml`: the worked example of the house format, read before writing.
- `app/cadence/adoption.py` (`RosterEntry`, `parse_position`): what the loader accepts, and why `start` exists.
- `app/cadence/sync.py:61-63`: notes count as done touches, which is the reason for step 6.
- `.claude/reports/opportunity-scan-2026-11-29-crm.html`: why this skill exists (opportunity #1).
