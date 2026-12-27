# Calumet — Changelog

## v15.5 — 2026-12-27

### New screens

No new screens in this release.

### Improvements

- IMPORTANT: after updating, rebuild the dependency graph once for each org (Dep Graph, full recompute): the graph built by the previous version is flagged as out of date.
- Security (Windows): the key that protects your org tokens is now bound to your Windows account instead of an identifier stored on the disk. Nothing to do, the conversion happens at the first start. An older version of Calumet can no longer open the converted key without your transfer password.
- Renamed tabs: "VFPDeleteHelper" is now "ApexPage Deleter", "Field Security (FLS)" is now "Security", "Compare Orgs: Profiles & PermSets" is now "Profile System Permissions", "Compare All Profiles" is now "Compare Profiles · One Org".

**Profiles**
- Profile Changes: redesigned, with filters by type and a "Used by" column. It now finds every change when your Salesforce language is not English (most were silently missing before). Ambiguous labels are flagged and never written. The Retrieve folder is replaced only after you confirm.
- Profile System Permissions: one grid per org, unexpected Excel values are refused with their cell, the Deploy folder is replaced only after you confirm.
- Compare Profiles · One Org: real date of the local cache, "Used by" column, ticked profiles stay ticked when you filter, an incomplete read never replaces the cache.

**Dep Graph**
- Build the graph from the org, a folder or a git branch: the source is chosen in the org configuration, tab "AI & sources". Building from a folder or git is free. The screen says what the branch lacks, and calls nothing safe to delete meanwhile.
- A sandbox linked to its production can compute its own graph without losing the link, and switch between the two graphs. It can also read its branch in the production's git repository.
- The Explorer shows the fields a permission set gives, and the permission sets and permission set groups that give a field.
- Every connected app is in the graph, and a named credential leads to the app it logs in through. Custom permissions of profiles are now included.
- Faster recompute: email templates are read again only when they changed. A very long Apex constant no longer stops the build.

**Deploy and Retrieve**
- Deploy: "Deactivate before deploy" also handles flows and Process Builder. It names each flow version to delete, tests the deletion before the real deployment and, if Salesforce still refuses it, offers another way to delete them.
- Deploy: Refresh and "all tests" keep your list of tests. The simplified mode, which could not be turned on, is removed.
- Retrieve: new layout, with the package on the left. Merging ZIP files asks for confirmation and says what is erased; the preview of a ZIP can no longer change your real package.
- An icon beside each option of both screens. Deploy: the "Purge deleted components (sandbox)" option is no longer cut off.

**ChangeTracker**
- Search at the top, with an icon beside each option. Conflicts are the components you AND someone else modified, compared with your own account when no name is typed. The Custom Settings tab is removed.

**Object Activity and ApexPage Deleter**
- Numbered steps, tables one above the other, and a confirmation before a list is replaced. A ticked object hidden by a filter stays ticked, and the screen says so.
- Deleting an object also handles its record page, its flows and its quick actions in the right order. The check of files missing from package.xml no longer offers to delete files that package.xml declares.

**Security**
- Three named searches (user and object, profile and object, custom field), each with its result on one page. An unknown name no longer searches everyone.

**LoginAs, CustomMetadata Updater and Apex**
- LoginAs: the next session is described before you click, the debug trace is off by default, and favorites show the username and profile read from the org. Inactive users are flagged.
- CustomMetadata Updater: the Excel file is checked before anything is sent, deletions ask for confirmation, and Salesforce refusals are shown record by record.
- Apex: four areas (Run Apex, Compare & inspect, REST client, LWC tools). Running Apex or sending a POST on a production org asks for confirmation. Classes present in only one org are compared too.

**ConnectedApp**
- New type filter (Connected App, External Client App, Both) and coloured filters. The API calls page has an "Org code" tab: it shows the Apex classes of your org that call the app.

**Org configuration and Salesforce links**
- "Use My Domain" puts the org's own domain in its url. On a sandbox, "My Domain settings" reads and deploys the login rules of the domain.
- Salesforce pages open with Calumet's session: no more login page asking for a username and password.

**AI sessions**
- The AI report is now checked and displayed by Calumet: a missing or inconsistent answer is listed, ready to give back to the AI.

---

## v15.4 — 2026-12-21

### New screens

No new screens in this release.

### Improvements

- IMPORTANT: after updating, rebuild the dependency graph once for each org (Dep Graph, full recompute): the graph built by the previous version is flagged as out of date.

**Automation Radar**
- Each conflict can now be fixed, postponed to a date or accepted; the decision is kept in a journal with its proof, and a conflict that changes is shown again.

**Description Debt**
- Redesigned Families (three tabs, an "all" box, a bar that stays in view), Domains (cards first) and Sensitive (same layout).
- A single selector row sits above the actions; texts and empty states are clearer.

**Fields Not Used / CustomFields Usage**
- A field is no longer called safe to delete when the graph is incomplete (a missing file or an interrupted build); the full warning is shown in a tooltip.

**Dep Graph**
- More accurate graph: Apex comments and strings, labels read from object files, static resources no longer attached to an object.
- The end-of-recompute message also counts the methods that have no business card yet.

**Apex clones**
- Retouched copies of a class are now grouped by families, with a matching counter.

**Control**
- A change in the order of picklist values is shown as "order only".
- On layouts, a field becoming required or read-only is reported, and only the field that really moved is flagged.
- FlexiPage components with regenerated identifiers, flow positions and whitespace in code no longer show false differences; the check no longer fails on some valid files.

**History**
- Delete history really deletes the entry, and shows the Salesforce error if any.

**Search**
- Inactive validation rules are found too (marked inactive), including their formula; the progress bar no longer hides the search button.

---

## v15.3 — 2026-12-08

### New screens

No new screens in this release.

### Improvements

- IMPORTANT: after updating, rebuild the dependency graph once for each org (Dep Graph, full recompute): the graph built by the previous version is flagged as out of date.

**Org selector**
- The org list is never empty any more: when no checked group gives a loaded org, all your orgs are shown, and a checked group that no longer exists no longer empties the list.

**SOQL**
- The table now shows the whole result (no more Max display cap), and sorting and filtering apply to every row.
- Large results display about three times faster, and use half the memory while loading.
- Before running a query, Calumet checks that the result fits in memory and offers to run it with a LIMIT, run it anyway or cancel; an out-of-memory error now shows a clear message.

**Automation Radar**
- Conflicts now also show Apex code that writes a field outside any trigger (batch, controller, REST, invocable) facing a flow or workflow field update, with a "Code outside triggers" filter and a "+N code writers" marker on existing conflicts.
- The Conflicts page uses the full window width, and its "What to do with it" guide is organised in tabs.

**Dep Graph**
- Connect an LLM gains an Always-on tab: write CALUMET-AI.md, the page that tells any AI assistant where your graphs and sources are, and add a pointer to it in CLAUDE.md, AGENTS.md or GEMINI.md, at the root, in a project or globally, after a consent screen showing exactly what will be written.
- Pointers can be removed even without a licence.
- The graph now describes what runs when a record is saved: trigger events, flow entry conditions and decisions, validation rules, and the conditions above each write.
- The empty Method notes screen now explains what a method note is and the three steps to get one.

**Unused Queues**
- The Named by column shows a number; the detail explains in plain words how each item uses the queue.

**Audit**
- New Type filter; the category counters follow it.

**Fields Not Used**
- Changing org clears the previous org's results, and the "no dependency graph" banner only appears after a search.

### General
- A failed Tooling connection now records its real cause in the log instead of an internal error.

---

## v15.2 — 2026-12-05

### New screens

No new screens in this release.

### Improvements

- IMPORTANT: after updating, rebuild the dependency graph once for each org (Dep Graph, full recompute): the graph built by the previous version is flagged as out of date.

**Unused Queues**
- The screen is now free.
- Workflow rules, approval processes and buttons now count as users of a queue.
- Your decisions on a queue (Keep, Ignore, Mark deleted, Undo) are kept, logged, and the queue moves to the Decided group.

**Logs**
- New SOQL budget tab: the Salesforce counter, the @testSetup queries that stay counted until Test.startTest, managed package and Custom Metadata queries shown apart.
- Execution chain shows the real object of each DML, the repeated queries, and a new Ask AI tab.
- Units of the Cascade tab can be dragged around; one click puts them back.

**Org Discovery**
- The Details of an object cycle are split into tabs, with a new Verification counts section and an AI session that proposes the counts to check.

**Dep Graph**
- A Visualforce email template now leads to its components, and the code that sends it to the template.
- The graph warning sits next to the badges.

**Analytics**
- Reports kept in personal folders are now read everywhere (inventory, daily snapshot, user activity); a private report is never proposed for archiving.

**Picklists**
- A sandbox now reads the report filters of its linked production org, and names it.

**Value Sets & Record Types**
- New Cited (absent) column: values still cited by a flow, rule or Apex but missing from the value set.

**Description Debt**
- The Sensitive data view shows the short name of a family, with its token next to it.

**Org report**
- Each dimension says what it was measured on before its findings.
- New Business Map section, listing only the zones confirmed by a person.

**Org configuration**
- Each OAuth app of the vault names the org it was created in; the list only offers the apps valid for the org.
- New "Write ECA files to a folder" button: writes a deployable External Client App, with ready-to-copy sf commands.

**SOQL**
- Numeric result columns sort as numbers and are centred.

**General**
- Ctrl+V works again in code editors.
- The log window reopens after a screen change.
- Fewer errors and warnings at startup.

---

## v15.1 — 2026-11-29

### New screens

No new screens in this release.

### Improvements

- IMPORTANT: after updating, rebuild the dependency graph once for each org (Dep Graph, full recompute): the graph built by the previous version is flagged as out of date.

**Licensing**
- The dependency graph is now free: build it from your org and explore it in Dep Graph without a license.
- Every screen now uses the graph without a license: who uses a field, what is dead, what a change would touch (Picklists, Field Catalog, CustomFields Usage, Object Activity, FeatureGrappe...).
- Org Discovery and Analytics are now free.
- Still with a license: the audit screens, the AI features built on the graph (AI sessions and packages, Connect an LLM), sharing the graph through your org or with linked sandboxes, building it from a source folder, the Apex clones audit and the MCP server. Without a license, their AI buttons are hidden on the free screens.

**Deploy**
- After a deployment, the security check now also covers new Visualforce pages and custom objects (Read access), and warns when an access only goes through permission sets that no active user holds.
- No more warning for a permission set that the target org does not have yet (there is nothing to compare).

**Retrieve**
- The package path no longer overwrites the filter of the metadata tree.

**Dep Graph**
- New "Method notes" view: prepare business notes for your Apex methods with an AI session, read them and keep the accurate ones.
- The result of Ask AI and of the notes import stays on screen.
- The other screens now see a graph reloaded or rebuilt in Dep Graph without switching org.
- More accurate graph: exact method-to-method calls, a comment or a string no longer decides the type of a variable, and a forgotten testMethod no longer turns a production class into a test class.

**CustomFields Usage**
- Field detail in a resizable side panel, picklist value status shown as badges, and a summary banner.
- Mass analysis and Org sync sections can be collapsed; the object library can be hidden and shown again.
- Tighter columns (the Reports column was removed); clicking an object of the list reloads it.

**Field Catalog**
- Generate with no analysed object now tells you what to do instead of writing an empty catalog.

**DataSeeding**
- New traversal tree with a Focus view; remove an object from the configuration, ignore a query of the traversal, parent/children pills.

**Logs**
- Cascade: click a unit to filter on what leads to it and what it launches.

**Automation Radar**
- New "Last word" column and filter: which automation writes a field last.
- More accurate writers: an Apex writer counts only when the writing method is reached from a trigger, flows without a trigger order run by activation date, screen flows count as one writer (the user), Activity fields are split into Task and Event, and a field update fired by nothing is no longer a writer.

**User Access Score**
- New flags: ABOVE PEERS (with its filter and a page explaining each badge), PRIV (critical permission held by a non-admin) and JOB (an account that owns scheduled Apex is no longer marked dormant).
- The Marginal column is explained in a page, hovers fit in one sentence, and custom permissions weigh as custom permissions.
- Session permission sets are shown apart and outside the score, Standard ones are never proposed for removal; UnAssign stays possible by hand on a Session row.
- The profile of a Salesforce robot account is marked unreadable, never read as "no rights"; an old score cache says so instead of showing an empty table.

**Access & Provenance**
- The Overview opens on a "Start here" panel: one count per signal, one click to the filtered accounts.
- Cards are ranked by their most serious signal, signal weights can be set in Calumet, and each flagged account shows its sensitive rights.
- New signals: inactive account still called by a tool, logged in outside SSO, MFA facts; new filter "Signal + sensitive rights".
- The review window is shown as a timeline of the collected days; SSO gateway incidents no longer raise Failed logins, and logins/day only counts successful logins.

**Permission Blast, License Right-Sizing, Permission set overlap, User Access Comparison**
- Standard permission sets are never targeted and are named as provided by Salesforce; session permission sets are never counted as permanently held.
- An account that owns scheduled Apex is no longer counted as dormant.

**General**
- Every tooltip now uses the readable white card.
- The second-org lists keep your choice when the org list reloads, and open screens reload the org list when it changes.
- Faster metadata loading: record types and field descriptions are read in one query instead of one per object.
- Update: an unknown previous version no longer replays every past migration.

---

## v15.0.1 — 2026-11-22

### New screens

No new screens in this release.

### Improvements

**General**
- Help: the title of the help page of the "Compare Orgs: Profiles & PermSets" screen now matches the menu.

---

## v15.0 — 2026-11-22

### New screens

No new screens in this release.

### Improvements

**General**
- IMPORTANT: the dependency graph format changed. After updating, open the dependency graph screen and run "Recalculer depuis l'org" (full recompute) once for each org. Older Calumet versions refuse a graph written by this version.
- Dependency graph: the analysis of unused items now takes into account inactive flows, triggers and rules, scheduled classes and old flow versions, so fewer live items are reported as unused and fewer dead ones are missed.
- Dependency graph: a dependent picklist now depends on its controlling field, so the impact of changing or deleting a controlling field is shown. Many more references are now read (permission sets, apps, quick actions, record types, flows using Apex-typed variables, e-mail templates, workflow time triggers).
- Dependency graph: the incremental rebuild is faster and safer. It is checked against a full build regularly, an interrupted rebuild is flagged as incomplete, two rebuilds of the same org can no longer run side by side, and a layer that fails is reported instead of looking fine.
- Data seeding: the steps are now walked with Previous / Next, the export asks what to do with heavy objects (the decision is remembered), automations on the target can be switched off before the export, a clear warning appears before an import into production, and the starting query is checked and explained before you move on. A new Traversal tree window shows the order in which objects will be exported.
- Security: Calumet is protected against the Java Base64 vulnerability (CVE-2026-114938) on every launch.
- All pop-ups now open on the same screen as Calumet (multi-screen setups).
- Help: the "?" button of each screen now opens the right help page, and several screen descriptions were corrected to match what the screen does.
- Demo organisations: several screens work on demo data.

---

## v14.4.1 — 2026-11-15

### New screens

No new screens in this release.

### Improvements

**General**
- macOS downloads are available again (Apple Silicon and Intel). Same content as v14.4; see the v14.4 notes below. If you are coming from v14.3.1 or earlier, rebuild your dependency graph after updating.

---

## v14.4 — 2026-11-15

### New screens

- **Unused Queues** (licensed) — lists the queues nobody uses, crossing what names a queue in the metadata (assignment, auto-response and escalation rules, Email-to-Case / Web-to-Case settings, code) with what actually goes through it. A "Check transit" button verifies a single object on demand.
- **Release Updates** (free) — every pending Salesforce Release Update with what it touches in your org, one decision per update (ready / not ready, and why), and a link from an affected component to its referents in the dependency graph.

### Improvements

**Object Activity (deletion package)**
- The deletion brief gains an ORG FACTS section: record counts, scheduled jobs, report usage, external API callers, and public / private reports built on the report types concerned. A fact Calumet could not read is never written as 0.
- The AI review prompt reads these facts as evidence; the former "UNVERIFIED" verdict becomes "ORG-CHECK", and each ORG-CHECK row carries a question ID, with a table of the open questions.
- Fields of an object being deleted are now checked for blockers too; Roll-Up Summary fields that sum the batch are removed automatically first; FlexiPage field instances are edited out automatically; a new Blocking column separates blocking referents from the ones Salesforce repairs itself.
- A formula that would be neutralised gets a proposed constant (not imposed), and the brief names what reads it.

**Dep Graph**
- More accurate graph: SOQL traversed lookups, FROM aliases and subquery fields; Visualforce child relationships, iteration variables and compound merge expressions; assignment / auto-response / escalation rules, queues, Case and Lead settings; Process Builder.
- The graph now records what its build was able to see, and scheduled jobs are refreshed on every build.
- Explorer: the "Filter by type" panel is folded by default and clearly visible; viewer badges are larger and readable.
- **After updating, rebuild your graph** ("Recompute from org"): the graph format changed and a full rebuild is required.

**DataSeeding**
- New Masking tab and masking at export (off by default): personal data is replaced with consistent fake values, a "Preview masking" button shows the result before export, and a masking report lists what stayed in clear.
- Import checks picklist values refused by the target, lists the values to add, and accepts a picklist mapping file.
- An empty numeric cell stays empty when the field allows it.

**Org Discovery**
- New merge report (licensed): compares two orgs to prepare an org merge.

**Field Catalog**
- New "Ask AI..." arbitration: a prompt with locally pseudonymised entity names, then "Load the AI answer" and a "Review the proposals" window to accept or reject each proposal. A fill-rate measure now stays fresh 180 days.

**Formula**
- Screen redesigned: syntax is checked as you type without the org, fields and picklist values are checked against the describe, a condition evaluates the formula on 10 records, and a safe suggestion is applied in one click (Ctrl+Z undoes it).

**Access & Provenance**
- Accounts view: Android / iOS filters, clickable mixed use, remaining count, sort and one-click reset; the coverage bar shows the login days kept, and the "Sync with org" result opens as a readable page.

**Limits**
- New "Platform Event subscribers" sub-tab, with a warning on direct subscriptions to a Platform Event.

**Control (Deploy Check)**
- Ask AI now includes the package.xml, the new components and their status in the prompt.

**Deploy**
- A warning before deploying permission sets you have not reviewed in the diff; the diff popup can be resized.

**Connection**
- The OAuth app choice is centred on your own External Client App, and a deployable External Client App template can be exported from the screen.

**General**
- A tab opened with Ctrl+K can be kept in your profile ("Keep in <profile>" banner or right-click); the shortcut list is now a readable page and includes Ctrl+K and Ctrl+R; arrow keys and Enter work in the command palette.
- SOQL: an aggregate without alias (count(Id)) is no longer shown as an empty column.
- Double-clicking an Id no longer fails on large orgs.
- Uses sfd when installed for org list and project conversions (falls back to sf).
- AI sessions: proposed session name, progress bar while preparing, and Calumet detects when the AI has finished.

---

## v14.3.1 — 2026-10-29

### New screens

No new screens in this release.

### Improvements

**Connection**
- The OAuth app choice "Calumet connected App" is always shown when you configure an org, instead of being hidden behind a global setting.

---

## v14.3 — 2026-10-29

### New screens

No new screens in this release.

### Improvements

**Connection**
- Org configuration: the generic "External Client App" option is gone (an External Client App belongs to one Salesforce org, so a shared one could never work). The default is now called "Calumet connected App", and the "OAuth app" block sits above the OAuth "init" button, where you choose it before connecting. An org that still had the old option falls back to "Calumet connected App".
- Sign-in with your own External Client App now works: the authorization request carries PKCE (S256), which Salesforce requires for these apps.
- Calumet config > OAuth apps: the column and the introduction text that wrongly suggested one app could serve several orgs are removed for now.

**Logs**
- A log can now be followed as a chain: four views, the list first, with the names of flows, triggers and classes instead of Ids, and where in the code and who re-triggered each finding.
- New Execution chain page, opened directly from the Logs menu, which is now split into four blocks with short labels and icons.
- New Impact view: what a log wrote, and what it could have written, with the flows linked to the dependency graph.
- "Copy for AI" copies the findings as Markdown, with their definition and blind spots.
- The log content is escaped before it is displayed, and a 16-17 character token that is not an Id no longer breaks the name resolution.

**Field Catalog**
- Usage detection keeps only references that prove a use, shows the date the fill rate was measured and the last observed write; a multipicklist no longer has all its values flagged as orphans.
- The export for the coming "Ask AI" arbitration (selection by track, size budget, one file per object) is in place; the screen follows in a later release.

**General**
- Preferences menu: grouped in blocks (Cache, Profiles, Theme) with readable labels and icons.
- New "Text size" setting (Calumet config > Page display) for the generated pages.
- Generated pages (Radar, Execution chain, Migration, Readiness, Stories, License, cockpits and the small pages) share one palette, one scale of text sizes and one set of fonts; white text on coloured badges is now readable.
- Changing the screen list on a multi-DPI setup recreates the window, so drop-down lists no longer open 400 px off.
- Access & Provenance: more room between the badges of the cards.
- Dependency graph: reading it now needs a license, like building it. Screens that can work without it (Package builder, unused FlexiPages, WebLinks and Layouts, the field tabs) keep working, without the graph-based columns and verdicts. Licenses are on request for now, free subject to acceptance.
- The MCP tools graph_health, object_deletion_plan, field_change_cost and org_zones answer "needs a Calumet license" instead of an empty result when no graph license is present.
- A license that expires during a session now warns once and leaves a reminder badge; licensed features stay on until restart.
- The updater now remembers the highest release installed and refuses an older signed release, even when the installed version cannot be read.

---

## v14.2 — 2026-10-19

### New screens

No new screens in this release.

### Improvements

**Description Debt**
- Writing descriptions is now one Ask AI card: a single AI session handles the whole campaign, heaviest fields first, with a trial on 10 fields before the full run.
- The review of the AI's texts is built into the screen instead of a popup: "Read these" first, then "The rest" (ticked, accepted in one click) and what is already settled, with a column saying why a text deserves a read, and Excel export and import.
- Families, Sensitive and Domains move to a fourth "Classification" view, out of the 1-2-3 route; the Sensitive page no longer fails before showing its AI reviews.
- Glossary: a single Ask AI button opens the shared AI session window; acronyms are sent sorted by impact, the model scores each answer, and the review opens on the model's answers ("Not an acronym" first).
- Glossary: acronyms seen only once are set aside and left out of the counts; "Not an acronym" verdicts from the model are accepted on import.
- Glossary: switching org, re-scanning, pulling or loading an answer no longer loses unsaved decisions silently; you are asked to save or discard them.
- Glossary: the Org sharing footer says when this computer last published and pulled, and the answer language comes from your preferences.

**Business Map**
- Ask AI opens the AI session window; the AI's answer is written in the session folder and a "Load the AI answer" button imports it as proposals.
- The glossary is passed to the AI as advice (no blocking window), with figures taken from the live glossary, and titles spell out meanings instead of acronyms.
- Technical details are split into sub-tabs by type, and names are shown as tiles.

**Org Discovery**
- A single confirmation page before running the audits says what will run, how long it takes, and whether to reuse or rebuild the dependency graph.
- AI brief opens the AI session window; "Load AI answer" brings the enrichment back and refreshes State of play.
- Architecture is clickable: cards open their tab, each class or object expands the names behind its figures, each async type lists its classes; object cycles get an Ask AI per cycle and the Migration view becomes Architecture tabs.
- The score page shows readable audit names, findings per dimension in tabs with their grade, and a wider layout.
- Page titles no longer show a square next to an emoji.

**AI assistant sessions**
- The session window opens before any folder choice (the folder is picked inside it), explains in four steps who does what, and carries the "Load the AI answer" button.
- The proposed session name starts with the org name, a progress bar shows while Calumet prepares the session, and Calumet offers to make the chosen folder the default for all orgs.
- Only one "Move AI workspaces" window opens at a time per org and folder.

**Analytics**
- The Copy and Open terminal buttons of the AI steps now work.

**Dep Graph**
- The Profiles snapshot line only appears when the audit trail shows a profile change since the snapshot; the Apex clones button and menu are hidden for now.

**Object Activity**
- The blocker filter is visible (banner, tinted source row, Clear filter) and Via shows the number of candidates; classes, triggers and pages with a lowercase prefix can now be promoted.
- The Ask AI report separates manifest changes from source edits.

**CustomFields Usage**
- An "include managed fields" option analyses the fields of installed packages, and "Show managed objects" adds their objects to the selector.

**Picklists**
- Dependent fields show a "dependent on X" badge, in the list and in the field header.

**DataSeeding**
- A configuration form, a safeguard on Prepare, an Error types column and a popup to resume an import.
- Filters are split to stay under the SOQL limit, audit dates are left out, record locks are retried and errors are readable.

**Deploy**
- A warning appears when a class or trigger is deployed with an API version above 66.
- "Deactivate before deploy" now sends only what a workflow rule needs, so the deactivation no longer fails.

**Sandboxes**
- Deleting a sandbox offers to delete its Calumet org configuration too, instead of blocking.

**ChangeTracker**
- The Parent column of a Lightning page shows its object.

**General**
- Building a package no longer fails on a component without a name.

---

## v14.1 — 2026-10-13

### New screens

- Business Map

### Improvements

**Business Map (new screen)**
- A new screen shows your org as functional zones and lets you give each zone a business name: validate the names your AI assistant proposes, rename a zone, choose between old names after a rebuild, and confirm subject areas; each zone opens on an overview, its technical details and what to review.

**Analytics**
- Archiving a folder of reports no longer needs a prior download of every report: the reports are read from the org when the batch is built, up to 200 at a time.
- "Download reports" is now "Index report usage": it opens a window that explains what the files are used for, keeps running while you work, and can be stopped and resumed where it left off.
- Reports whose definition is obsolete are now recognised and flagged; report types still in development show their age and the reports that still use them.
- Groups and references are tabs instead of collapsible sections, and an Ask AI button, active only when something is ticked, replaces the instructions; subscriptions load faster and each step shows how long it took.

**Deploy**
- A "Purge deleted components (sandbox)" option, shown only on a sandbox when the package deletes something, empties the recycle bin so a deleted object can be deployed again right away.
- The post-deployment security check no longer flags fields that the same deployment deletes.
- An error while reading the deployment details no longer stops the deployment, and the screen says what was run; deployment status is read correctly on every org.

**Object Activity**
- A deletion work package now only delivers the fields its package lists for an object being deleted, so the deployment no longer fails with "Not in package.xml".
- A test class is only proposed for deletion together with what it tests, and never when it would leave a remaining class without a test.

**Sandboxes**
- You can create, refresh and delete a sandbox from the screen.

**Access & Provenance**
- The daily monitor rebuilds its report when a day is archived, warns you when an Analyse would repeat what it already has, and reminds you to sync.

**Dep Graph**
- Custom metadata records are now read, in an optional layer: the classes, objects and fields they name become links, and picklist values they cite are shown as cited, or as "unsure" when the match is only partial.
- Omni-Channel queues, routing and channels are now part of the graph.
- Building from an SFDX folder is much faster: documents and content assets are no longer converted.

**Orgs Configuration / Calumet Config**
- The "AI & sources" tab now starts with its two choices, the metadata folder and the AI work folder, then a ready-to-copy sentence for your assistant, and shows how much each folder weighs on disk.
- A default AI work folder is set in the AI tab of Calumet Config and can be overridden per org; a page explains how it differs from the output folder.

**AI assistant sessions**
- A window guides you when you start a session; Codex and Antigravity sessions stay inside their own folder, and Claude sessions can edit their folder without asking each time.

---

## v14.0 — 2026-10-11

### New screens

- Omni-Channel

### Improvements

**Omni-Channel (new screen)**
- A new audit screen checks whether Omni-Channel routing really serves your production requests: skill combinations no available agent covers, requests waiting on a status their record no longer has, presence configuration gaps. You only record decisions here; the analysis is shared with the assistant tool.

**Picklists**
- The value matrix is now a single page with the fields on the left and a search box.
- Each picklist value shows who cites it (code, flows, formulas, validation rules, reports, list views, Lightning components) and whether that citation actually runs; click the cell to see why.
- Inactive record types no longer count in any verdict, and person-account record types are taken into account.
- An Analyze with AI button prepares a review of the values that look deletable, and the JSON export now carries the signals behind each verdict.

**Automation Radar**
- The Async and Retrigger Risk views show one tile per object with the detail in a side panel, instead of a long scroll.
- The execution order of automations has been corrected (after-save flows run after workflow rules and processes), and the retrigger analysis now looks at the conditions that guard each trigger call.
- The conclusion of an AI review comes back on screen, on the tile and at the top of the panel.

**License Right-Sizing**
- An Analyze with AI button reviews proposed downgrades user by user, and verdicts are refreshed with what happened since the licence snapshot.

**Access & Provenance**
- An Analyze with AI button reviews the whole org, and a new signal flags users who logged in after being deactivated.

**Audit**
- A Sync history button keeps a monthly history of the audit trail and logins in sync with production; Extract does it automatically once an org has been synced, with a reminder at the start of each month.
- The audit trail cache never deletes history any more, and the toolbar and columns are lighter.

**Dep Graph**
- The graph can be built from your own metadata folder (MDAPI or SFDX) instead of a retrieve, and says where it comes from and what that folder cannot prove.
- Many more references are understood: picklist values, Omni-Channel skill rules, emails sent by Apex, published events, record types named by Id, and the value written by each Apex update.
- Calumet now keeps what it produces (graph, audits, decisions, descriptions, client report) in one output folder of your choice, and migrates existing orgs to it.
- End-of-build messages are written in plain language.
- The dependency graph shared through the org, or copied from production to a sandbox, now carries every file its screens read (picklist value citations, dead-metadata verdict, integration links, cross-checks, source coverage...), and a test guards against forgetting one again.

**Screens moved to a single web page**
- Search results, List Views, PermSet Overlap, Sharing Settings, All Relations, CustomApp Diff, profile comparisons, Orgs Fields Compare, Profile Permissions and Picklist Dependent are now readable single pages instead of stacked lists and tabs.
- The Relations screen has been merged into All Relations, which hides managed-package objects by default and sorts by name or number of relations.

**Analytics**
- User and dashboard names are shown, cards are numbered and collapsible, and Analyse only recomputes what changed.

**Dead Metadata**
- The deletion cockpit removes the workflow rules, field updates, alerts and triggers of a first-wave object before the object itself.

**CustomFields Usage**
- Publishing or loading the field usage analysis to the org now merges object by object, keeping the most recent analysis of each object, instead of replacing everything.

**General**
- Filters across many screens are now exclusive colored pills with counters, with readable hover help.
- Button colors now say what the button does (read, save, export, destroy), consistently across screens and web pages.
- Every table supports Ctrl+C copy, empty tables say why they are empty, and long messages wrap instead of being cut off.
- Loading now shows a bar with a label next to the button instead of a spinner in the middle of the window.
- SFDX commands no longer freeze Calumet while they run.

---

## v13.1 — 2026-10-03

### New screens

No new screens in this release.

### Improvements

**Orgs Configuration**
- The window no longer opens flattened when only a few orgs are configured.

**Dep Graph**
- The build button reads "Compute from org" when the org has no graph yet.
- A sandbox that displays its linked production graph no longer offers to build its own.
- A custom metadata type that points to another one (Metadata Relationship field) now appears as a relationship in the data model.

**General**
- Menu entries no longer end with "...", which read as cut-off labels (Dep Graph Tools and sharing menus, Description Debt, License).
- The record deletion confirmation (SOQL screens) is now in English, and its Cancel button is no longer green.

---

## v13 — 2026-10-03

### New screens

No new screens in this release.

### Signed updates

- Every update is now checked against a digital signature before anything is installed: a file that does not match exactly is refused, and an interrupted update rolls back to your current version.

### Security

- Excel files are now read and written with Apache POI 5.5.1, which fixes known vulnerabilities in Excel file reading.
- The Salesforce sign-in only listens on your own machine and rejects forged sign-in replies; XML files are read without external entities; a refreshed token is never written in clear text when no master key is set; shared dependency-graph packages can no longer write outside their folder.

### Improvements

**Empty Roles** (formerly UserRoles)
- See when each role was emptied and created and what still references it, run a free check without the dependency graph, and get warnings before deleting.

**User Access Score**
- Assign / UnAssign asks for confirmation on a production org before writing.

**Object Limits**
- Sorted by usage % by default, with red / orange / yellow / green badges.

**RecordTypeUsage**
- The number of queries is announced before extraction, with a choice to read or extract, a progress bar, automatic reading per org, failed objects listed, and an Export to json that includes the definitions.

**Fields Not Used**
- Exclusive Graph refs filters, a counter that says what it hides, and an Export to json.

**UnusedApexMethod / Object Relations**
- Results now open in an interactive page; unused methods are grouped by class, with exclusive filters, and a double-click opens the class.

**All Relations**
- The Legacy SOQL option is gone (the fast extraction does the same); one reference is shown, then "+N more".

**Dep Graph**
- Roles are now linked to the sharing rules, queues, groups, approval processes and alerts that use them; field links on Event/Task fields declared on Activity are no longer lost.
- References window: all columns visible and centred, full names, and the Active column only appears when a row is inactive.

**General**
- Calumet uses about 10% less memory on large orgs.
- Three rarely used screens were retired: SoqlCounter, RemoverHelper and FlexiPagesConditionalRules.
- Org Discovery: a shorter confirmation dialog.

---

## v12.3 — 2026-10-01

### New screens

**Analytics** — the reports, dashboards, folders and report types of a production org, in a
step-by-step path: see what nobody runs, archive abandoned dashboards first, then reports, then
hide unused report types. Each step comes with a ready-to-copy instruction for your AI assistant,
and reports can be downloaded in a resumable background run.

### Improvements

**CustomFields Usage**
- The API usage estimate opens in a clear window: a gauge of your 24-hour API limit, the detail per object, and objects already analysed left out of the total.
- A floating monitor follows the analysis: org, one progress bar per object (listing ids, then analysing), record counts, why an object was skipped, and a Stop button; you are warned when the machine is busy.
- The monitor now shows the download of record ids for each object, instead of bars that froze near the end.
- Objects already analysed are skipped before their record ids are downloaded, not after.
- Large objects download much faster: pages of record ids no longer wait 5 seconds each.
- File contents (ContentVersion and other file fields) are never read, so file objects no longer download every file.
- When you start an analysis, you are warned about selected objects with few custom fields, and can remove them or go on.
- The Progress and Records columns of the monitor now sort correctly, and your sort is kept.

**DataSeeding**
- The free version now seeds up to 10,000 records per run (was 1,000), and a free license is available on request; the export warns you when the volume exceeds the limit.
- A plan that no longer matches the Start query is flagged in red; changing the Start query asks first, then clears the plan and the exports derived from it.
- Redesigned Config step (numbered cards, Save & Next) and a Legends window explaining the columns, limits and buttons.

**Orgs Configuration**
- A red PROD badge and a Production / Sandbox / Unknown filter; an org linked to a production is now recognised as a sandbox.

**SFDX**
- The org list fills itself at startup when the sf CLI is installed.

**Access & Provenance**
- A Details button on account cards lists every login of the period; login times get filters and a reading guide; server-side OAuth hops no longer count as a country.

**Automation Radar / Flow Migration / Object Activity**
- "Start AI session" works in a folder of your own and reads the dependency graph in place; an Open folder button sits beside every AI prompt.

**Dep Graph**
- More accurate links to profiles (lookup filters, formulas, page visibility rules); the Dashboards view moved to the new Analytics screen.

**General**
- Tab chooser: tabs sorted alphabetically, a new Seeding filter, and licensed screens are hidden without a license.
- Calumet now only contacts Salesforce and GitHub: charts are bundled in the app, and the connection test probes github.com instead of google.com.
- One field no longer shows two overlapping suggestion lists; button labels no longer end with "…".
- SOQL autocomplete suggests standard objects again on installed versions, the "Default queryable objects" window is no longer empty, and rebuilding an Apex debug log works again.
- Settings: the "Use restrictive connected App" option is gone; new installs always use the restrictive connected app (an install that had unticked it keeps its setting, so existing connections keep working).
- Security hardening: audit pages can no longer run code coming from org data; the OAuth sign-in checks the server certificate name; archives can no longer write outside their folder; on Linux the browser is opened without going through a shell.
- The in-app help pages no longer contain real customer data.

---

## v12.2 — 2026-09-29

### New screens

**Metadata Bundle** — build a deployable package from a few seed components: Calumet proposes
their neighbours from the dependency graph, grouped by type, you include or exclude each one
(reversibly), preview the package.xml live, then generate the package and retrieve it. A manual
add covers types the graph does not model (queue routing, presence and messaging configs,
embedded services, Apex test suites).

### Improvements

**Access & Provenance**
- Daily connection monitoring: an org can be monitored once a day automatically, without being
  opened; the "Collect now" button is gone.
- "Refresh API callers" says what it does, and is hidden for orgs already monitored daily.
- Countries: hover a country code for its full name and the account's login history (days, IPs);
  unapproved countries show in red; a popup lists every country seen with an "Approved" checkbox;
  accounts can be filtered by country.
- New "Two countries, one day" signal. Hovering a same-day entry details that day (countries, IPs,
  apps, statuses), and "Show login times" fetches the exact login timeline from the org.
- A period slider narrows the analysis window; actor cards on config changes can be pinned open;
  each signal badge has its own colour.

**Deploy**
- Pre and Post destructive changes each get their own tab (only the first one found was shown).
- The deployment reason is saved per project and pre-filled the next time the project is opened.
- A "Preview changes" button goes straight to the diff against the target org.
- The failure report separates component failures, test failures and coverage warnings, each
  counted.

**Description Debt**
- Glossary: a new "Ask AI" step hands every unjudged acronym to your AI CLI (one line to paste),
  and a "Review" step loads its answer. What the model read in the org is offered for one-click
  confirmation; what it only knows from general knowledge arrives as a hypothesis you accept or not.
- Glossary > Ask AI: a long list is worked in blocks of 40 (one sub-agent per block when your CLI
  has them) and the answer file is saved after every block — a stopped session no longer loses
  everything, and the last acronyms get the same care as the first.
- Glossary > Ask AI: steps 2 and 4 say they become available once step 1 has written the
  instructions; "Load the AI answer" is now step 5 (step 6 goes to Review), and both stay greyed
  until the model has written its answer.
- Glossary > Review: "Risk" is renamed "Impact" with Confidence right beside it; the Status column
  is gone, leaving room for Evidence; the import report opens tall enough to read without
  scrolling.
- Glossary > Review: once every packet is empty, search, legend and decision buttons step aside
  (Save stays while something is unsaved; opening Settled brings them back). A Cancel button beside
  Save drops unsaved changes; on Settled the decision buttons only show once an edit needs saving.
- Glossary > Hypothesis: rows arrive ticked — untick what you doubt. Accepting with every row still
  ticked asks first and names the high-impact ones.
- The glossary can be published to and pulled from a shared store in the org, so a team shares its
  decisions; conflicting decisions are listed at publish time instead of being resolved silently.
- An acronym's occurrences in Apex and Flows open as text; acronyms seen only in developer tags
  (signatures, debug-log prefixes) are flagged as noise.
- The built-in AI suggestion loop for field classification was retired from this screen; AI help now
  goes through your AI CLI.

**Dep Graph**
- New "Apex Clones" view: groups of duplicated Apex code (production, test-only, literal copies).
- New "Dashboards" view: which dashboards are reachable and how, with search, verdict filters and
  a live progress indicator.

**Object Activity**
- AI-assisted deletion review shows a Details popup with the exact pre/post/package.xml proposed,
  warns about orphaned package.xml entries and email templates that would survive a deletion,
  applies safe mechanical source cleanups (formula, lookup filter, layout) itself, and survives
  closing and reopening Calumet.
- A deletion batch is checked against the dependency graph before the AI review, so the AI only
  covers genuine blind spots.

**History**
- Two backups can be compared with each other, not only a backup against the org.
- The search filter matches what the table shows (name, author, date); other fields need an
  explicit prefix.

**SOQL**
- On narrow screens the "Saved queries / Export" block hides behind a toggle button instead of
  truncating every label.
- Records are deleted from the Id column only; Delete/Backspace no longer deletes while you type in
  a cell.
- A cancelled query no longer keeps showing "Fetching x / y" over the next one.

**Validation Rules**
- Extraction runs in the background with a progress bar instead of freezing the window.

**Relations**
- Type badges filter exclusively (click = only that type, click again = all).
- All Relations / Relations by Object: the primary master of a junction object shows as
  "Junction (P)", and junction parents are flagged "Controlled by".

**Logs**
- "Create / Update" stays disabled until a debug level, duration and entity name are entered.

**Org Discovery**
- Objects and Apex classes are no longer ranked in the same top list, and each count says what it
  counts.

**AI assistant connection**
- The connect popup has Quick start and Help tabs: one ready-to-copy sentence per use case (guided
  audit, one-off question) instead of a long brief to paste.

**General**
- Tabs renamed: "Profiles Editor" is now "Profile Changes", and the seed-to-package screen shows as
  "Metadata Bundle" (it was wrongly titled "Compare 2 Profiles").
- Windows, multi-screen: Calumet is now Per-Monitor DPI aware (declared in Calumet.exe). Moving the
  window to a screen with a different display scale (e.g. 100 % -> 150 %) no longer leaves the
  toolbar, the Org selector or its menu misplaced — the window is re-created at the right scale
  (brief flicker).

### Fixes

- Compare 2 Profiles/PermSets: the "Compare 2 Profiles" sub-tab had lost its title and description,
  and a stack trace was logged at startup.
- Per-record Tooling queries (validation rules, workflow rules, flows...) no longer open one
  connection per record — they could time out on large sandboxes and silently return an incomplete
  list.
- Validation Rules: extracting twice no longer lists every rule twice.
- FlexiPages filter rules: extraction crashed when the cache held a deleted or non-record page.
- Soql tab could open completely blank on a 150 % screen (corrupted emoji image cache) — the cache
  is now repaired automatically at startup.
- Calumet config window: the Security section was cut off at the bottom; "Manage default queryable
  objects..." failed with "Stage already visible".
- Change Tracker: a multi-second freeze the first time the screen was opened.
- Search, Debug, LastRecords, Formula: after a failed extraction these screens show an honest
  partial result instead of stale or misleading counts.
- PermissionSet: opening a permission set popup while its cache was still loading crashed.
- Profile Changes: label translation works again (it failed silently for most fields).
- The org's display language could stay stuck in English after a crash or with two Calumet
  processes on the same org.
- Object Activity / Dead Metadata: more accurate dependency graph (roll-up summary fields, objects
  never retrieved directly, custom console components, formula references, custom labels and
  layouts), so fewer false "dead" flags and safer deletion batches (report types, orphan fields,
  email template folders, approval processes).
- DataSeeding: the active configuration can no longer be switched while an export/import runs.
- Org score: the "Automation Conflicts" term, which measured zero on every org, no longer weighs on
  the score (the data is still shown).
- Confirmation popups are centred when they open and no longer leave the application waiting after
  they close.
- Errors that left a tab blank are now written to calumetTool.log.

### Notes

- Screen descriptions are refreshed on first launch (new tab titles, restored sub-tab description).

---

## v12.1 — 2026-09-16

### New screens

No new screens in this release.

### Improvements

**SOQL**
- The autocomplete suggestion list now opens right under the line you are typing on. It used to
  anchor to the top-left corner of the query panel, so on anything longer than one line it appeared
  far from the caret — and on a multi-monitor setup with different scaling it could open on another
  screen entirely.

**Compare 2 Profiles/PermSets**
- A third sub-tab, "Profile vs Permission Set", compares a profile against a permission set
  directly, alongside the existing Profile and Permission Set comparisons.

**Object Activity**
- "Ask AI" hands a deletion package to a model and brings its proposal back into the screen.
- "Build work package" produces a package again, and a source folder that looks empty no longer
  stops the screen from offering what there is to edit.

**Dead Metadata**
- The referents popup no longer repeats the same component several times when the graph knows it
  under more than one name (trigger, class and page aliases).

### Notes

- Screen descriptions are refreshed on first launch. The file had not been delivered since v11.8,
  so its newer entries were missing from installed copies.

---

## v12 — 2026-09-14

### New screens

No new screens in this release.

### Improvements

**General**
- **Linux downloads are back.** The previous release was published without any Linux package at all, so the Linux button on the download page led nowhere. Linux is built and published again.
- **Help panels read properly again.** On installs set up before March, the built-in help of 74 screens displayed garbled characters where bullet points belong. The corrected help text is delivered on first launch.

---

## v11.8 — 2026-09-14

### New screens

- **Description Debt** — see which objects and fields nobody ever documented, have descriptions drafted for you, review them inside Calumet, and push the accepted ones back to the org. It also keeps a glossary of your acronyms, so every proposal speaks your own business vocabulary.
- **Value Sets & Record Types** — an org-wide view of your picklist vocabularies: which value sets are exact duplicates of each other, which values a record type actually offers, and which fields consume each list.
- **Access & Provenance** — who really reaches your data, through which connected app or integration, how Calumet knows it, and what it cannot see. A daily collection builds a history that outlives your org's own log retention.
- **Dead Metadata** — the metadata nothing points at any more, from the verdict down to a ready-to-use deletion package, with a guided route and a record of what you decided.

"Compare 2 Profiles" is no longer a screen of its own: it is now the **Profile** sub-tab of **Compare 2 Profiles/PermSets**.

### Improvements

**Dep Graph**
- The build now tells you where it is: a progress bar with a readable step detail, per org, instead of a bar that stayed empty and looked frozen.
- The three optional retrieves run in parallel, so a full rebuild finishes sooner.
- The impact popup opens as a real window.
- The screen shows how far the documentation campaign has got, and what still needs a human.
- A new setting turns the dependency graph off, so you can see exactly what each screen loses without it.

**Org Discovery**
- The landing page is a grid of selectable tiles instead of a list.
- A banner says where the org stands, and a complete audit can be launched from the screen.
- The sequence of steps is visible, including the one that has no button.
- Decisions you already recorded in Dead Metadata no longer count as open debt.

**Automation Radar**
- "Busiest saves" shows the top 5 with an inline diagram instead of a long list.
- The Objects view is a grid of clickable tiles, with the detail in a popup.
- A handler called from a trigger counts as a writer again, and the async view reads the radar's writers instead of guessing them.
- The nature of each side of a conflict is a column you can filter on.
- Two accuracy problems fixed: a guard was hiding 36 real cross-writes, and the test-class filter matched nothing — 45 undecidable rows removed.
- Verbose blocks moved behind a "Details" button, and timelines fill the available width.

**Flow Migration, Permission Blast, License Right-Sizing**
- Two-row toolbars, so labels stop being truncated.
- Permission Blast: field permissions left behind without their field are now detected, and two different problems are reported as two different findings instead of one.

**Fields Not Used, CustomFields Usage, Dead Metadata**
- Deletion proposals are far more careful: silence is no longer taken as consent (on a real org, 1 027 proposed deletions became 189), an entry point is never proposed just because nothing points at it, a layout is only removed with its object when that is certain, and a chain containing something undeletable is no longer treated as safe.

**Object Activity**
- The Delete Helper lets you tick exactly what you delete and see the relations instead of just a count.
- The reference table no longer truncates, and the toolbar offers one button at a time.

**Field Catalog**
- The keep score no longer grades fields nobody has ever looked at.
- The two different meanings of "required" no longer mix.

**Logs**
- Compare two logs side by side, auto-refresh, and purge the cache.
- The Apex call tree highlights exceptions in red and shows self-time, with a governor-limits panel.
- SOQL 101 reports real total rows and sorts by worst volume.
- A deletion refused by the org is now visible on screen.

**SOQL**
- An "Edit mode" toggle on the editor.
- Exporting a large result set is faster and uses far less memory.

**DataSeeding**
- The seeding path reads as a sequence of steps rather than a form.
- Upsert by External Id, a "Retry Failed" button, a replayable failed-record CSV, and an inline progress log.
- An exhausted API quota is reported as such instead of being retried as a temporary error.

**Unused Apex Methods**
- In production, every private method used to be reported as dead — fixed. When the analysis is incomplete, the tool now says so instead of answering anyway.

**Permission Set**
- Assignment date and real change date are separate columns, with a filter in days.

**Orgs and connections**
- Local folders for sandboxes that no longer exist on Salesforce can be deleted, and the orphan list opens straight from the result that found them.
- OAuth applications live in one global vault instead of being re-declared in every org.

### General

- The org health grade never travels without the base it was computed on ("B (8/12)", never a bare "B"), unknown data counts as neutral instead of perfect, and every dimension tile says which audits feed it.
- Connection robustness: connection setup and socket timeouts are bounded, any 2xx response counts as a success, a write is never silently replayed, and a single HTTP client is reused.
- Speed and memory: permission scans, access-log reading (800 MB of heap down to 16), metadata corpora and SOQL exports are now streamed instead of accumulated in memory.
- One visual convention across audit reports and popups: numeric columns centred, long columns wrap instead of truncating, two-row toolbars, and a calculation in progress is no longer announced as "nothing found".
- Org folders are migrated to a new layout automatically on first launch, one org at a time, so a failure costs one org and never the whole set.
- The conversational audit assistant now covers the whole route — what to do next, the deletion plan for dead metadata, the glossary, and the description campaign — so most of an audit can be run without opening a screen.
- A demo mode can serve a fully anonymised org, so Calumet can be shown without exposing any client data.

---

## v11.7 — 2026-08-03

### Improvements

**General**
- Self-healing library repair — the updater now checks every library the application declares and re-downloads any that is missing, so a partially updated install repairs itself on the next launch instead of failing to start.

**SOQL**
- The query editor recovers its syntax colouring on existing installations.

## v11.6 — 2026-08-02

### New screens
- **Org Discovery** — a 6-view analysis hub that reads the dependency graph to give an overall picture of the org: state of play, architecture, security posture, performance, migration and a unified technical-debt register, with an A–F Org Health Score.
- **Automation Radar** — an execution map per object and event showing where Flows, triggers, workflow rules and processes overlap or conflict, split into five focused views instead of one dense page.
- **Flow Migration** — a prioritized, risk-ranked migration plan for workflow rules and processes that reach end of life.
- **Permission Blast** — shows who actually loses (or gains) access before you change a profile or permission set.
- **License Right-Sizing** — tells you which seat each user actually needs, based on what they really use.

### Improvements

**Dep Graph**
- A sandbox can now display its linked production graph live, and sandboxes link themselves automatically; the interface is fully in English.
- The viewer opens on the Explorer, hides empty sections, and its payload is 73% lighter, so it renders far faster and no longer re-renders on every restart.
- You can open the exact source file and line of a reference directly in your IDE from the viewer.
- New "alive only through tests" signal, an Orphan tests view, test-only clusters and the option to hide test classes; the signal is also surfaced in Fields Not Used, CustomFields Usage and Object Activity.
- Security analysis now covers field-level security and per-operation CRUD, and Apex references to platform events are no longer missed.
- A stale graph cache now announces itself instead of silently returning outdated results.

**SOQL**
- Records can now be edited directly in the result table, including mass-setting a value on several rows, with picklist-aware editing and validation before saving.
- A new "All fields" toggle for SELECT *, and a cleaner toolbar, autocomplete and editing experience.

**Picklists**
- Usage is now shown with graduated badges and a centered value matrix; copy-paste from the tables works again.

**Search**
- The Usage column is split into Direction and Relation, with a pivot-search button, usage badges and a proper loading state.

**PermissionSet**
- The screen no longer freezes when you open it, the history is easier to read, and the audit-history popup gained a Name column and more width.

**User Access Comparison / User Access Score**
- New actions on permission sets, a merge assistant, scoped facts (tabs, apps, record types), and clicking a row now adds the user to the comparison instead of replacing the selection.

**All Relations**
- The Reference column is no longer truncated: a popup lists the full set of references, enriched with graph data.

**Logs**
- A filter-list popup, toggleable type badges with soft highlighting, and a rebuilt filter popup in the analysis window.

**Deployment**
- The post-deploy security check is now a readable table with an AI prompt and an alert on newly created permission sets, and it no longer floods the output with INVALID_TYPE/INVALID_FIELD messages.

**Comparison**
- Lines that only differ by indentation are no longer reported as changed.

**CustomFields Usage**
- Standard picklist fields are now analysed too, so unused values are detected on them as well.

**HistoryStorage**
- Evolution badges are now graded and keep their colors outside the IDE.

**Control**
- "Use Cache" is unchecked automatically when the window is opened after the cache was built.

### General
- Every text field in every screen now has a clear "x" button.
- Switching orgs is much faster: the screens that did synchronous work now load in the background instead of freezing the interface.
- Tabs were renamed and re-described from a single source, with multi-category filtering and no more Dev/Admin segmentation.
- Aggregate queries are safe on Large Data Volume orgs, and data skew / relation power analysis was added.

---

## v11.5 — 2026-07-22

### New screens
No new screens in this release.

### Improvements

**PermissionSet**
- The last-modified date is now taken from the org audit trail, and a per-permission-set History popup shows who changed what over the past six months (built in the background so it opens instantly).

**Logs**
- The debug-log analyser was reworked: a non-blocking popup, a statistics bar summarising log entry types, and a smoother tree view.
- The Status column no longer stretches when a failure message is long.

**FlexiPage Diff**
- Modified cards now show a visible expand chevron and highlight the exact inline differences, with a force-refresh option.
- Fixed encoding glitches (dashes/ellipses) in the diff output.

**Control**
- You can open a component-level FlexiPage diff popup directly from the Control table.

**Fields Not Used**
- Field references are now read from the Dep Graph instead of re-querying the org, making the screen faster and consistent with the other analysis screens.

**Field Catalog**
- The top panel and column headers now stay pinned while you scroll the catalog.

### General
- An Intel (x86-64) macOS build is now available in addition to Apple Silicon — both Mac types are now covered. Windows and Linux are unchanged.

---


## v11.4 — 2026-07-18

### New screens
No new screens in this release.

### Improvements

**Dep Graph**
- Link confidence is now shown as colored badges with a star rating, and every reference carries a colored dot indicating how it was detected — proven, heuristic or dynamic.
- The dependants counter now counts each component once, instead of being inflated when the same component is detected through several methods.
- Groups you expand by hand now stay open when you toggle a filter.
- Dependency detection is more accurate: custom buttons and links, New-action Lightning component overrides, SOQL sort clauses and Flow record-lookup field mappings are now traced.

**Calumet Config**
- A new "Anonymize metadata names (Demo mode)" option masks object, field and class names during live demos.

**General**
- A macOS build is now available, alongside Windows and Linux.

---


## v11.3 — 2026-07-18

### New screens
No new screens in this release.

### Improvements

**CustomFields Usage**
- Sort the analysed-objects list by name, record count or date, with a one-click direction toggle.
- The progress bar reappears when you return to the screen while a mass analysis is still running.
- A "delete ids after analysis" option frees disk by removing the record-id files once a run finishes.
- Publish the computed analysis to the org and load it back on another machine to share results without re-running.
- The API-usage confirmation popup no longer cuts off its last line.

**Dep Graph & Storage Evolution**
- Fixed a crash that could close the application when opening these screens.

**Field Catalog**
- The Standard, Managed and Formula filters now start unchecked by default.

### General
- Fixed an intermittent freeze where switching screen categories could stop screen switching until a restart.

---

## v11.2 — 2026-07-03

### New screens
No new screens in this release.

### Improvements

**Tab chooser**
- The tab picker popup now has a category filter bar to quickly narrow the list of screens by category.

**SOQL**
- Multiline queries are now handled correctly in query backup, autocomplete and syntax highlighting.

**DataSeeding**
- Exporting now requires a configuration directory: a clear guard with a red message prevents runs that would otherwise fail.
- The export guard dialog was redesigned for readability.

### General
- Metadata retrieve polling now uses a capped exponential backoff (about a 34-minute ceiling), reducing load during long retrieves.

---

## v11.1 — 2026-06-21

### DataSeeding
- Disabling automations now also covers Validation Rules and Workflow Rules via a unified metadata deploy pipeline — the backup ZIP is the single source of truth for the pre-disable state.
- Check Status now shows how many flows, triggers, validation rules and workflow rules are pending restore when the org is disabled.
- The import progress table now shows how many records were actually inserted when errors occurred (e.g. 7030/7381), making partial imports easier to assess.

### General
- Fixed the org selector losing its displayed name after a config reload (e.g. after a deploy or org edit).

---

## v11 — 2026-06-13

### New screens
- **PermSet Overlap** — Compare two or more permission sets side by side and identify redundant or conflicting permissions across your org.

### Object Activity
- Objects with dependencies now show a Dependencies column — click any row to load its Tooling API dependency list on demand.
- Status badge filter buttons (Active / Stale / Empty) appear above the list for instant narrowing. Last Modified column is sorted by default. Object name is shown in bold.

### User Access Score
- Six-component score breakdown (Field, Setup, Custom and more) is now shown directly in the detail panel.
- Configurable weight profiles let you re-score users instantly without re-extracting data.
- Effective (deduplicated) scores now drive ranking and color coding.
- Permission-set names in the detail table are clickable links that open the record in Salesforce.

### ComparePermissionSet
- Permission-set XML files are now reused from the toolingCache populated by the Permission Set Dump screen, skipping a redundant Metadata API download when data is already available.

### Permission Set Dump / Popup
- Duplicate and missing permission set components that were previously silent are now extracted correctly.
- Checkboxes in the popup replaced with visual emoji indicators.
- The permission-set description is now shown in the popup header.
- Underlined, single-click column names open the corresponding Salesforce record directly.
- Double-click on field/object rows opens the correct section in Salesforce setup.
- The Settings URL in the popup is now clickable.

### Object History
- The rename popup now pre-fills the current name for faster edits, with a Clear button to start fresh.

### TestClass
- Hide checkboxes are now mutually exclusive (hiding one set un-hides the other).
- A Package.xml button lets you export passing classes as a deployment package.
- Delete Selected is disabled when nothing is selected.

### ChangeTracker
- A single "Use Cache" checkbox replaces the previous options; the cache date is now color-coded by age.

### DataSeeding
- A Related Objects button lets you select objects related to the seed object for inclusion in a seeding run.
- A Main column scopes relation traversal from the seed object.
- An interactive Tutorial button opens a step-by-step guided tour.

### General
- The application now adapts its minimum size to the screen, preventing content clipping on small screens. The top bar is scrollable when the window is very narrow.
- Auto-update now uses GitHub Releases as the primary channel, ensuring reliable delivery of future updates.
- GitHub Actions workflow added for cross-platform packaging — produces self-contained Windows/Linux ZIPs with bundled Java.
- Local Maven repository committed to source control — enables CI builds without manual dependency setup.
- SQLite JDBC library (sqlite-jdbc 3.49.1.0) added.
- Fixed a crash on first launch when setting up the keystore: the popup now opens and saves correctly.

---

## v10.10 — 2026-05-20

### General
- Fixed a regression where the tab description panel (title, "?" button, description text) stopped displaying after upgrading from v10.x. The migration runner was re-applying v9.x migrations on every v10.x upgrade due to a version comparison bug, which overwrote the descriptions file with an outdated version.
- Fixed the migration runner to use file-position-based ordering instead of string comparison, preventing any future re-application of already-applied migrations.

---

## v10.5 — 2026-05-20

### General
- Tab help descriptions now load correctly when running from a fresh JAR installation, without requiring a previous installation.

---

## v10.4 — 2026-05-20

### Control
- A new Permission Set merge popup lets you compare and selectively copy permissions between two permission sets, with color-coded status badges, row highlights, and a Take All button.
- Fixed a regression that prevented double-clicking a Salesforce record link in the merge popup from opening it in the browser.
- The diff count for permission set files now accurately reflects only meaningful changes (whitespace-only differences are no longer counted).

### Relations
- Metadata cache is now initialized correctly on the first extract, preventing empty columns when no cache exists yet.

---

## v10.3 — 2026-05-08

### General
- Internal stability fixes and dependency updates.

---

## v10.2 — 2026-04-28

### General
- OAuth authentication flow fixed (ServerSocket and SimpleHttpServer compatibility).
- JVM argument fix for HTTP server module.

---

## v10.1 — 2026-04-14

### General
- OAuth hotfix applied.

---

## v10.0 — 2026-04-01

### General
- Major version release with new features and improvements.

---

## v9.9 — 2026-02-01

### General
- Stability improvements and bug fixes.

---

## v9.8 — 2025-12-01

### General
- Stability improvements and bug fixes.

---

## v9.7 — 2025-10-01

### General
- Stability improvements and bug fixes.

---
