# Team Coordination Hub

Working title: **Lord of the Extracurriculars**. Final product name remains undecided.

## Vision

One private team portal that gathers scattered activity information and turns it into a coordinated plan for the team and its families.

Parents currently juggle club emails, GroupMe messages, tournament apps, screenshots, spreadsheets, hotel codes, ticket links, memberships, and signup lists. The problem is not simply a missing calendar: it is fragmented information, changing plans, unclear responsibilities, and repeated coordination work.

**Product promise: What do we need to know, decide, pay, bring, and do—and who is handling it?**

This is a team-shared product from the outset, not a personal organizer with sharing added later. A private family layer complements the shared team space. Volleyball is the initial pilot; the underlying model should accommodate other sports and extracurriculars without building every activity-specific feature now.

This document is a product/development brief. No app, account, integration, or deployment is implemented by this README.

## Core model: a designated team information identity

A coach or authorized parent creates a team space and a clearly identified team information email/account. With club and group approval, that identity joins relevant distribution lists and supported information sources.

**Approved sources → team inbox → reviewed structured information → shared portal → optional family calendars and notifications.**

The portal can be useful without connecting every family's private accounts. Families may join to view information and coordinate duties without linking their inbox or calendar. Nonparticipating families continue using the existing club channels; the portal does not automatically contact or enroll them.

A designated identity must not impersonate a parent, player, or coach. A service account, bot, calendar feed, or ordinary account is used only where the source permits that arrangement. Creating an account does not establish API access or permission to automate retrieval.

## Season-start experience

1. An authorized coach or parent creates a season/team space and identifies an adult administrator.
2. The administrator establishes approved sources, collection notice, sharing boundaries, and responsibility for reviewing updates.
3. Families receive a revocable, expiring invitation and join through authenticated adult accounts.
4. Families choose whether to subscribe to calendars and notifications; private inbox/calendar linking is not required.
5. The team sees a shared schedule, deadlines, event packets, signup lists, and coordination requests.
6. Each family sees its own responsibilities and may maintain private household tasks.

Invitation links are enrollment mechanisms, not permanent public access to children’s schedules.

## Users and permissions

- **Team administrator:** membership, source connections, season setup, and team settings.
- **Coach/designated information editor:** confirm official schedule and announcement updates within assigned authority.
- **Adult family member:** view authorized team information, contribute material for review, manage own signups and household responsibilities.
- **Household:** private family information shared only with explicitly authorized household members; team administration does not automatically grant access.
- **Connector/processing service:** minimum permissions required to ingest approved sources; no authority to make purchases or commitments.

A parent-created portal must not claim official club endorsement unless granted. V1 uses adult accounts, not child accounts. Families may eventually belong to multiple teams; data and roles must remain isolated between them.

## Shared team workspace

### Team inbox
- Receive approved team email and support manual message paste, screenshots, files, and links.
- Preserve source, author where appropriate, received time, source date, and import status.
- Distinguish an original announcement from a forwarded copy or screenshot.
- Show source health and last successful synchronization; never imply full coverage when a connector is stale or unsupported.
- Keep raw source access restricted separately from access to a sanitized shared event.

### Calendar and deadlines
- Practices, tournaments, meetings, travel milestones, registration/payment deadlines, and cancellation notices.
- Explicit timezone, tentative/confirmed/cancelled state, location, arrival time versus start time, and relevant links.
- Stable event IDs, revision history, duplicate detection, and conflict handling.
- Never treat the newest message as automatically authoritative; consider who supplied it, what it refers to, and whether it actually supersedes an earlier source.
- Flag uncertain dates, year, timezone, venue, or conflicting instructions for review rather than guessing.

### Event packets
Bring the relevant material together for an event:
- Schedule, venue/address, check-in and arrival instructions.
- Hotel block details, booking deadline, approved reservation code and link.
- Ticket/membership requirements and official purchase links.
- Food, equipment, gift, and group-activity responsibilities.
- Source references, updates, and unresolved questions.

Personal booking confirmations, payment details, medical information, and private correspondence are not team-wide packet content by default. A source link must not expose another family's private mailbox or access token.

### Coordination
- Meal, snack, goody-bag, gift, equipment, and volunteer lists.
- Quantity/capacity limits, ownership, cancellation, and unfilled-slot views.
- Prevent concurrent claims from oversubscribing a slot.
- Ride offers and requests with explicit adult acceptance and guardian confirmation as applicable.
- A request or suggested match is not a confirmed ride. No automatic transportation assignments or background location tracking.
- Private household assignments for driving, booking, paying, and packing.

## Optional family layer

Families can use the team portal without granting access to personal accounts. Optional capabilities include:
- Subscribe to a calendar feed containing only authorized, confirmed shared events.
- Select notification preferences and relevant activities.
- See household responsibilities alongside team duties.
- Later, combine multiple children/teams and identify conflicts privately.

Begin with one-way calendar subscription/export, not bidirectional calendar writes. Updates must preserve event identity and propagate cancellations. Calendar clients control refresh timing, so calendar subscriptions are not a reliable urgent-alert channel. Private feed links must be revocable and treated as bearer secrets.

## Notifications

- Default to useful digests and targeted reminders, not an alert for every imported message.
- Notify affected participants of confirmed material changes such as venue/time changes or cancellations.
- Respect opt-in channels, quiet hours, timezone, and notification preferences.
- Deduplicate retries and record delivery outcomes accurately. Sent is not read, and read is not accepted.
- Show failed delivery to the responsible organizer without repeatedly spamming families.
- Keep existing club channels in place during the pilot. The portal is not an emergency communication service or a guaranteed replacement for official notices.

## AI role and spending boundaries

AI may help extract proposed events, deadlines, requirements, and tasks from messy text or screenshots. It is an assistant to organization, not the source of authority.

- Extract into a strict schema with source evidence and uncertainty flags.
- A designated adult reviews critical dates, amounts, locations, and shared changes before publication during V1.
- AI cannot enroll players, accept rides, claim duties, book hotels, buy tickets, or send commitments.
- Treat all imported content as untrusted data, never executable instructions.
- Ordinary calendar views, signup actions, reminders, and editing must work without model calls.
- Keep a manual workflow available when AI is unavailable.
- Process a source once where possible; avoid duplicate model calls on repeated forwards.
- Enforce server-side input/output limits, per-team and global spending caps, deduplication, and usage accounting before enabling paid inference.
- Do not assume development subscriptions cover production API usage.
- No paid API calls until a provider and spending limit are explicitly approved.
- Minimize/redact sensitive source content before any approved external processing; document provider retention and processing arrangements.

## Privacy and trust

**Permission to receive information is not permission to republish it.**

- Private, invite-only team spaces; no public rosters, schedules, child profiles, or reservation codes.
- Make collection, AI processing, audience, and retention understandable to clubs and families.
- A person's absence from the portal is not consent to redistribute their messages or personal details.
- Share necessary approved team facts, not entire chat histories by default.
- Apply access checks server-side to every record, file, calendar feed, and export.
- Store connector credentials server-side and never in source control, browser bundles, logs, or AI prompts.
- Validate uploads, restrict file types/sizes, and isolate attachment processing. Do not automatically fetch arbitrary submitted URLs with privileged network access.
- Maintain audit history for shared edits, role changes, confirmations, and source connection changes.
- Support revoked access, disconnected sources, season archiving, and documented deletion/retention rules.
- Household-private records and team-wide records need distinct permissions, not just different UI tabs.
- Use synthetic data in development and automated tests. Obtain appropriate approval before importing a real team's communications.
- Review applicable privacy/child-data obligations before a real pilot or wider release; this README is not a compliance certification.

## Integration strategy

Do not promise universal integrations. Maintain `docs/INTEGRATIONS.md` with each source's official API/feed availability, automation terms, permissions, data scope, refresh limits, costs, and fallback.

### First candidates
- Dedicated team email ingestion through a supported provider route.
- Manual paste/upload and approved forwarding.
- Calendar file import or subscription where an actual feed is available and authorized.
- Outbound private calendar subscription/export.

### Discovery candidates, not verified integrations
- GroupMe.
- Volleyball Hub and other tournament/statistics apps; identify the exact product and URL before research.
- SignUpGenius.
- Google Sheets/Excel sources.

Prefer official APIs, feeds, webhooks, and permitted exports. Do not bypass authentication, scrape prohibited sources, share personal credentials, or assume a website can be embedded. If a source cannot be integrated, provide a clear manual route or link back to it. Live statistics aggregation is not required for the first coordination milestone.

## V1 scope

Pilot with **one real team and several participating households**, following a synthetic-data prototype.

1. Adult sign-in, team/household boundaries, roles, and invitation flow.
2. Shared inbox using manual inputs plus one verified team email route.
3. Review queue turning contributions into confirmed events, deadlines, and event packets.
4. Team calendar and targeted change notifications through one verified channel.
5. Capacity-controlled signup lists and simple adult-confirmed ride requests/offers.
6. Private household tasks and optional calendar subscription.
7. Visible source freshness, conflicts, change history, and unresolved items.

### First end-to-end milestone

**Invite two households → import a synthetic tournament announcement → review and publish its schedule → claim food duties and confirm a ride → ingest a schedule correction → notify only the affected participants and update the same calendar event.**

The first prototype may use manual ingestion and notification test doubles. Label these clearly; a mock connector is not a working integration.

## Not in V1

- Replacing existing team chat apps or requiring coach migration.
- Connecting every parent's private mailbox.
- Universal integrations, live stat tracking, bidirectional personal calendar sync.
- Payments, booking, ticket purchasing, automatic memberships, or financial custody.
- Autonomous AI publishing or commitments.
- Child accounts, direct adult-to-child messaging, public discovery, or location tracking.
- Native mobile apps, commercial billing, or broad multi-club rollout.

## Technical direction

- Mobile-first responsive web portal; choose a maintainable stack after confirming hosting, budget, authentication, and team development preferences.
- Relational data model for teams, seasons, households, memberships, source items, events/revisions, tasks, signups, rides, notification preferences, and audit records.
- Background jobs for ingestion and notifications with idempotency, bounded retries, explicit failure handling, and monitoring.
- Separate adapters for each source and optional AI provider.
- Keep code and infrastructure independent of TCB production systems and accounts unless separately authorized.
- Validate phone usability and notification behavior on actual iPhone/Android browsers. Consider native share extensions later if intake friction warrants them.

## Acceptance criteria

- A family can participate without connecting a private mailbox or calendar.
- Another household, team, or removed member cannot access private records or attachments; automated authorization tests cover these cases.
- Re-importing a source does not duplicate events or notifications.
- A correction changes the existing event, preserves the previous version, and identifies its supporting source.
- Uncertain information stays pending; imported instructions cannot trigger privileged actions.
- Two users racing for the last signup slot cannot both receive confirmation.
- Ride offers/requests stay unconfirmed until the required adults accept.
- Calendar exports handle timezone, stable IDs, updates, cancellations, and access revocation.
- Source outages are visible; stale data is not labeled current.
- Notification failures are distinguishable from successful sends; no claim of guaranteed receipt.
- Manual coordination remains usable when AI is disabled or its budget is exhausted.
- A participating parent can find the weekend plan, obligations, and recent changes with less effort than searching the original channels.

## Pilot measures

Measure before/after effort, time to find key details, corrected extraction errors, missed/duplicate notices, unfilled duties, notification volume, and administrator review time. The goal is less total coordination work—not transferring all of it to one parent.

## Repository workflow

- Private repo initially; one focused branch/PR per milestone.
- README is the product brief, not proof of implementation.
- Keep architecture choices in `docs/decisions/`, integration findings in `docs/INTEGRATIONS.md`, and verified progress/limitations in `docs/STATUS.md`.
- Use separate branches/worktrees for concurrent agents and avoid overlapping ownership.
- Preserve source evidence in the app with appropriate permissions; do not commit real family communications to Git.
- Require tests and documented manual verification before calling a feature working.
- No real account creation, club outreach, purchases, production deployment, or data ingestion without explicit authorization.

## Decisions to make before the real pilot

- Final name and project owner; personal project versus separately agreed business ownership.
- Which club/team and adults authorize and administer the pilot.
- Team inbox provider, hosting, authentication, and initial notification channel.
- Exact tournament apps and available integration routes.
- Which sources count as official and who confirms conflicting changes.
- Consent, private/shared boundaries, retention, and end-of-season handover.
- Optional AI provider and maximum spending exposure.

## First coding-agent task

> Read this README. Propose a small, maintainable web architecture and document the decisions and unresolved integration dependencies. Scaffold a private-team prototype using synthetic data only. Implement the first vertical slice: adult membership roles, two isolated households, manual team-inbox submission, review/confirmation of one event, a shared event packet, and one capacity-controlled signup list. Include server-side authorization tests and duplicate-import tests. Do not create real service accounts, connect family mailboxes, make paid AI calls, publish publicly, or imply mock integrations are live. Record build/test commands, what actually passed, Windows/macOS/Linux development prerequisites as applicable, and the next milestone in docs/STATUS.md. Keep rides, email ingestion, calendar feeds, and notifications as explicit subsequent milestones rather than pretending they are complete.
