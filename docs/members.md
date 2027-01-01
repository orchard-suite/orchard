# The members

Nine apps, each in its own repository, each belonging to one pillar and
doing one tending job first (`pillars.md` holds the seven pillars, and
`garden.md` defines the jobs). Seven own a pillar, and two of those own
the core pillars: Orrery owns Catalog, and Vantage owns Intent (decision
4009). Two are parts of Catalog: My Apps and Muster (decision 4005). redgreen took the
name Muster, and forgitten retired into it on 2026-11-23, once Muster
held each estate's machine reports through Tender (decisions 0017 and
5003). Its hub, store, page, and CLI are gone from each estate, and its
repository is archived. Two more members
belong to no pillar and stand on the floor: Rootstock (decision 0028) and
Toolshed (decision 0042). A floor member puts the platform in place, works
first, and nothing needs it (decision 0043). Their sections follow the
apps. Facts here were
read from each repository's `README.md`, `orrery.yaml`, and manifests on
2026-11-05, the table below again on 2026-11-07, and each tending job and
the shed on 2026-11-12. Orrery's ground was read on 2026-11-12, after it
was built. Graft was read on 2026-11-12, at v4.9.4, when it joined
(decision 0009), and again on 2026-11-18, at v6.2.0, with Trellis at
v5.5.0, for decision 4002. Vantage was read again on 2026-11-20, at
v2.27.2, for decision 0014, and Dispatch the same day, at v0.0.40, for
decision 0015. Graft was read again on 2026-11-20, at v6.6.0, and each
member's pillar the same day, for decision 4005. Orrery's reports were read on 2026-11-21, at v1.156.3, for
decision 2002, and its actions engine the same day, at v1.156.4 and
again at v1.157.0, for decision 6001. Vantage was read again on
2026-11-22, at v3.1.0, for decision 1001, and each member's store the
same day, for decision 3001. Muster, forgitten, Tender, and platformkit
were read on 2026-11-23, for decision 5003. Tender, Orrery, and Trellis
were read again on 2026-11-24, at v0.0.6, v2.1.1, and v6.0.0, for
decision 0042. Toolshed was read on 2026-12-30, at v0.0.30, for decision
0086. "Reads" lists the APIs an app's `orrery.yaml` says it
consumes.

## How they fit together

Orrery is the spine and the one board. It is the estate's control plane
and the console for the people who run the platform, and every other
member is an engine behind it that keeps a panel of its own (decision
1002). Most members read it, and several
write back to it. Annals is the record: the members that act post to it.

Every member pushes an inventory of what it holds into the catalog
(decision 1001). The catalog lists those things, and the member stays
their home. Seven members write to the catalog today. Vantage's is
partly built: a workspace's members, counts, and storage, and the runs
it tracks, are owed (the roadmap).

An agent gets its instructions and its tools through three members
(decision 0086). Toolshed holds the estate's one manifest: who gets which
tools and which layer of instructions, and what each entry inherits from.
Vantage holds the words of every layer, reads the manifest, and works out
one stack for each person, builder, and job. Graft starts a sandbox with
that stack and those tools. A laptop asks Vantage the same question, so
the same person reads the same words in both places.

| App | Reads | Writes to |
| --- | --- | --- |
| Orrery | the forge's actions, Annals events, Graft's jobs, Alertmanager; each estate's activity logs, through a reader for each kind of log (decision 6006) | Annals, Dispatch (every action run, as events; every write an activity log records, as `change.written`) |
| Vantage | Orrery's catalog, the room Graft's sandboxes stand in, and each person's computer through Tender | Orrery (its workspaces, documents, decision records, standards, kinds, items, delegations, agents, routines, job installs, connectors, publications, approvals, labor cost, and Sprout's use; owed: each workspace's members, counts, and storage, and the runs it tracks, decision 1001) |
| My Apps | Orrery's catalog and actions, Graft's requests, and, when an estate maps them, its service offerings | Orrery (its list of applications), Graft (a person's report about an app), Vantage (a person's ask about a service offering, as a request, decision 1010) |
| Tally | Orrery's catalog and the bill in it, Prometheus; owed: Annals's change record, to explain a cost that moved (decision 1014) | Orrery (cost on each namespace; owed: each account's cost and its forecast to period end, decisions 4015 and 1015), metrics over OTLP; owed: `cost.period_closed` on the broker |
| Annals | none | none; everyone posts to it |
| Trellis | Orrery, Prometheus, Loki, Tempo, policy reports, the forge, the registry, the vault, Azure Policy, Vantage (the standard's edition and its exceptions) | Orrery (open findings, verdicts, packs, and, when named, every rule, every waiver it weighed, and each rubric's assessments) |
| Muster | the forges, the identity provider (to sign in to a forge), Orrery's Argo syncs and incidents, each machine's report through Tender | Orrery (repositories, pipelines, services, deployments, issues, and each machine's checkouts) |
| Dispatch | Orrery, Alertmanager, the events products send it | Annals, Orrery (every incident), an estate's chat, mail, and text services (each product's notices, to channels and to people) |
| Graft | Orrery's actions and catalog, Dispatch's incidents, Vantage's change feed (what people say on its tickets, by a sweep), the forge (GitHub and GitLab), the agent runtime; owed: the estate's sandbox service and its sign-in provider (decision 0060) | Annals (every step of a request), Orrery (a lane's action, each plan's run, and each request as a record), Dispatch (its notices, and each release as a change), Vantage (each request's ticket as an item in its repository's work kind: its notes, claims, questions, and moves), the forge (the commits it lands) |
| Rootstock | each environment's apply record beside its state, each cluster's controller, the forge's release tags, the registry | Orrery (environments and landing zones as inventory, owed), Annals (every apply, rollback, and environment change, owed) |
| Toolshed | the shed file in the estate's repository, each tool's source and its proof, the estate's registry, what each machine holds through Tender | the estate's registry (every tool and pack it serves), the estate's installers (each pack, rendered), Orrery (admitted tools, packs, and installs as inventory in the `ai_` pack, owed), Annals (owed) |

Sprout is Vantage's assistant, and it stands beside another member's
pages too (decision 0063, point 13). The member shows the chat page
Vantage serves in a side panel, says what the person is looking at, and
lets Sprout move that page. The member keeps no copy of the chat, so a
person has one list of conversations everywhere. The panel and its
messages are one part of the suite's library `ui`. Orrery is the first to
show it, since v3.111.0, on Vantage v11.178.0 or later (read 2026-12-31).

## Where each keeps its data

An estate brings one managed Postgres server (decision 3001). Every
member that holds data takes its own database and its own role on it, and
signs in as its pod's workload identity, with no password (decision
3002), named for the member. No member supports two stores. Every member is on
the shared server today. One sits apart only when the need is real or
near, and Dispatch is the first expected to (decisions 3003 and 3004).
Everything an estate deploys for a member carries the member's name
(decision 6002). Four members keep one SQLite file
today and owe a move: each ships a mover that checks every row and leaves
the file as it was. Read from each repository on 2026-11-22.

| App | Store | Read at |
| --- | --- | --- |
| Orrery | Postgres, on a server it takes by setting. It signs in as the pod's workload identity. | v1.158.1 |
| Vantage | Postgres. It signs in as the pod's workload identity. Its chart's default is still a database cluster of its own, and taking the estate's server is the other mode (the roadmap). | v3.1.0 |
| Trellis | Postgres, only when an estate turns on its history. It signs in as the pod's workload identity. | v5.7.1 |
| Dispatch | One SQLite file. | v0.0.40 |
| Graft | One SQLite file. | v6.6.0 |
| Muster | One SQLite file. | v3.1.0 |
| Tally | One SQLite file for what agents used, only when an estate sets it. | v0.0.45 |
| My Apps | None. Its list lives in Orrery. | v1.1.0 |
| Annals | ClickHouse today. It owes a move to Postgres: the events add-only and split by month behind a port of their own, with a columnar store as a later step on a measurement (decision 3005). | v1.0.2 |

## Each app

### Orrery: Catalog, and the control plane

Orrery owns Catalog. It is also the estate's control plane and its
console, which is no pillar (decision 1002). The control plane is the one
service that holds the state of an estate's things and carries out
changes to them. The console is where the people who run the platform see
everything they own and act on it, as lists and actions. A member's
common lists and actions are reached here. A business app builds its own
portal and uses Orrery as an API, an inventory, an action runner, and an
approval system. No business logic lives in Orrery. A leader's page of
answers is not that portal: it is a Vantage dashboard whose widgets read
each member as the person signed in, and the member that holds a number
judges its light, against a budget kept on the number (decision 1028).

Its server is TypeScript on Node, read at v2.1.1 on 2026-11-23. It is
owed in Go, in one release that changes no behavior, after a freeze; its
web app stays TypeScript (decision 5005).

One graph of everything an estate owns and runs, with live status on top.
Blueprints (typed schemas for one kind of thing) define every list, page,
and form. The hub ships no model of its own; pushers run inside the estate
and only connect out. It also holds the self-service actions engine: a
button hands a payload to a backend the estate runs and records the
result. Pushers today: Kubernetes and Entra ID, plus a runner.

Tending job: the board, and the hands. It draws the estate as a sky: each
area of the catalog is a sector, and each kind of thing is a planet,
coloured by its worst status. It already holds calculated fields, trends,
and scorecards, so a repository's three numbers can live on its blueprint
with no new store. A gardener acts on many repositories through its
actions.

One layer down is the ground, in preview. A blueprint has a ground when an
estate's model says which of its fields mean loop, friction, and weeds.
Each entity is then drawn as a bed, worst first. A number field may carry
a budget, and its stake leans once the number is outside it. Today one
budget holds for every entity of a kind; a budget that reads each
entity's own bound, with a band for the middle light, is owed (decision
1015). The ground
also says where to go first, lists the templates entities were started
from and which have fallen behind, forecasts which numbers are about to
leave their budgets, and runs one action on several beds at once. A
switch shows all of it as tables under plain names. The hub ships no
ground of its own. An admin opens the view to nobody, to the people named,
or to everyone, and a new hub opens it to nobody (decision 4001).

It also keeps reports. A team defines a report once and publishes it
again and again, and each published copy, an edition, is kept. Every data
set is read as the report's owner, so an edition is the owner's view of
the data, frozen on the day it was published. A publish tells the
report's recipients through Dispatch. At v1.156.3 whoever may see a
report's home sees the report. Decision 2002 says a report is private to
its owner and admins, and the owner shares it with people, a team, or an
audience, as a saved query is shared. Naming a recipient is a share. That
is owed (the roadmap).

Decision 6001 says work that waits for a person, or runs long, is never
held by the thing that asked. Since v1.157.0 the engine can start one job
for each run: a starter the estate runs starts one container the moment
the run is approved, and the job holds its own identity. A run is given
up only when the hub has not heard from it, never because a fixed time
ran out. Each estate still owes its own starter (the roadmap).

### Vantage: Intent, its owner

Vantage owns Intent, one of the two core pillars: what the estate
decided, what must hold, and where it is going (decision 4009). It is an
estate's source of truth for intent, hierarchy, and exceptions (decision
4008). It holds the estate's decision records, its
standards (one line per position, built for each scope and published in
editions), the procedures that explain them, the rule packs that check
them, and the exceptions to them. It reads the organization's tree from
the catalog, judges nothing, and enforces nothing. Its own records say how
(VAN-3017 to VAN-3022, VAN-5007, and VAN-5008). At v4.15.0, read on
2026-11-27, all of it is built: the scope tree, positions, standards and
their editions, lines that every scope below inherits, conflicts sent to a
steward, a workspace bound by its owner and the program it serves, and
exceptions a line's steward grants. Since Trellis v6.5.0, Trellis
installs a scope's edition and takes its exceptions from Vantage alone.

It also holds an estate's plan and its work (decision 0051): roadmaps
whose state is read from proof, and work items whose kinds and lifecycles
are data, which agents claim, work, and hand to each other. Vantage
tracks the item; the tool that owns the work keeps its content, and
Vantage never calls a tool. The plan and the work are part of Intent:
where the estate is going, item by item (decision 4009). At v5.12.0,
read on 2026-12-06, it pushes its kinds and its items to the catalog,
each item with the evidence that put it in its state.

It is where an estate runs its programs, agents first (decision 0052).
People own the work; agents run it under a delegation from the owner, and
propose what they may not do alone. It takes the place of the trackers
built for people, at each team's own pace: a team's tracker may be
mirrored one way, read-only, for as long as the team keeps it, and the
team cuts over in one act when it chooses (decision 0057); a team that
wants no mirror moves its open work in once. At v4.17.1, read on 2026-11-28, an
agent acts as itself for a person, a claim belongs to one run, an item
has an owner, a delegation, and a scope, a kind builds on another kind,
due dates show, and commits on GitHub or GitLab name their item as proof.
At v5.12.0, read on 2026-12-06, standing delegations, proposals, risks
and requests, forecasts, status editions, insights, one program read, and
its events on the estate's broker are built too.

It holds the reasons behind what it says is true, as one justification
graph (decision 0065). A record, a box, a page, a standard's line, a
proposal, and an item each say what they rest on, with their sources.
A change to a source marks everything that rests on it stale, up the
chain, and trust in a claim is worked out from the graph's shape. The
same graph holds claims about any subject a workspace is about. Its
evidence ties, conflict quotes, proposal evidence, item pins, and done
evidence move onto it. None of it is built; it is on the roadmap.

Its server is TypeScript on Bun, read at v5.12.0 on 2026-12-06. It is owed
in Go, in one release that changes no behavior, after a freeze; its web
app stays TypeScript (decision 5005).

It is also an estate's wiki, as part of one graph of things, not a
module beside it (Vantage decision 0004). At v5.12.0, read on
2026-12-06, finer access and shared bundles in a Library are built, and a
bundle whose audience is public reaches the public as a static site that
checks judge before it leaves (VAN-3089). A page tree, live pages that
know how fresh they are, and comments on a passage are on the roadmap. So
are a Markdown copy of each page of a public site, a count of the
searches that found nothing (VAN-3127), and changing a box's name or its
links where it is drawn.

Diagrams written in YAML, laid out and scored by the engine, rendered to
SVG, PNG, or interactive HTML. A hub keeps every version, merges edits, and
pulls live inventory from Orrery through connectors, so a diagram stays
true on its own.

A hub is also the home of a system's living documents (decision 0014). A
document holds its diagrams and its pages of prose together. A page is
Markdown that names the model's boxes by id, so a rename reaches every
page. Decision records live in a hub too, beside the diagrams of the
systems they decide about.

Presentations are Vantage's own (decision 0053). A deck is a view of a
document: slides in Markdown, each drawn in a layout, that embed the
document's diagrams live. An organization's designers own its styles and
publish them to its scopes. Reports stay Orrery's: a deck reads one
through Orrery's API, and its data blocks use the names of an Orrery
report's blocks. At v5.12.0, read on 2026-12-06, decks are written,
checked for fit at every save, rendered, and presented, a steward edits a
style in a builder, and a slide block reads a source. Styles published to
a scope and PowerPoint export and import have released code, and their
roadmap items are still open.

Vantage analyzes no source code. A code analyzer is an estate's own
runner, with its own access. It publishes a first set of pages and a
diagram into the hub. After that, people and coding agents keep them
fresh, and the analyzer only reports where they and the code disagree.
Caliper, the architecture analyzer in the shed, is a different tool
(decision 0083). It pushes its pictures and its map into a system's documents, and
Vantage holds and shows them.
Read on 2026-11-22, on its main branch after v3.1.0: a document keeps
files it never draws, a repository points at its document with one small
file, and an onboarding skill offers to write a project's first set. At
v5.12.0, read on 2026-12-06, its skills for records, roadmaps, work, and
programs read that pointer too.

Decision 1001 says a hub pushes an inventory of its workspaces into the
catalog: the members of each, how many documents and diagrams it holds,
and the storage it uses. A person sees there only the workspaces they own
or belong to. At v5.12.0, read on 2026-12-06, a hub pushes its
workspaces, documents, registries, records, standards, kinds, items,
agents, connectors, and publications to the catalog on every change, each
workspace with its owner and its level.

An admin sees what Sprout runs on: each node, whose each sandbox is, and
what fills first. Graft tells that room on the shared host's line, so the
hub holds no right in a cluster. A person's own computer tells its
processor, memory, and disk through Tender, at
`/tender/v1/readers/vantage`, behind the `device` door. The reader is the
module `github.com/orchard-suite/vantage/reader`, at `reader/v1.0.0`. A
chat's title and words are never shown (decision VAN-5104, read on
2026-12-30 at v11.84.3).

Tending job: sense. It shows the shape of the system, so a trace can
follow a problem across it.

### My Apps: Catalog, its front page

The front page. One tile per application a person may open, each with live
status, and a landscape of everything the estate offers. Things you can do
lists the Orrery actions the person may run. When an estate maps its
service catalog, a Services page lists what each department offers: do it
yourself opens the offering's Orrery action, and Ask files a request in
Vantage for the person, labelled with the offering and the way (decision
1010). It has no database: its list lives in Orrery.

Tending job: sense. It is where customers arrive, and where they say what
they need: a problem with an application goes to Graft, and an ask for a
service goes to Vantage.

### Tally: Cost

What each workload, host, agent, and job costs, in money and in capacity,
with right-sizing advice. Every collector turns on from configuration:
Kubernetes, power, Azure cost and advice, machines, AI providers, agent
token use, the bill from Orrery, and AI subscription limits.

Tending job: sense cost, and prune. Its right-sizing says what to cut
back. A shipper on each machine already posts every agent conversation's
tokens and the work it belongs to. Work a system starts on a model, a
stage, a job, or a schedule, is owed a second intake: one record per run,
by operation and unit, from which Tally watches the five shapes that waste
it (decision 4007).

Its cloud cost is owed a deeper answer (decisions 4015, 1014, and 1015).
Tally v1.14.0 reads one cloud by resource group and service, for three
windows, as metrics. It is owed rows by the day, account, resource,
service, and meter, in FOCUS, the FinOps Foundation's open billing
shape, with one adapter per cloud. From them it answers what moved
between any two periods, with price and quantity apart. It explains each
moved line from the change record Annals keeps, as matched, priced,
committed, unexplained, or blind, and judges nothing. It forecasts each
account to period end, beside the actual in the catalog. The budget is
the estate's own number on the thing, and Orrery judges the light. A
monthly review, its margins, and who gets what stay the estate's.

### Annals: Record

One record of what every person and agent did, across every product. One
event shape, append-only, shapes and ids only and never a value or a
secret. Products post through an API; people read a board; agents ask
through MCP. It records its own actions too: token changes, who was shown
people, and what retention deleted.

Tending job: sense and trace. It answers who, or which agent, did what.
It does not count where an agent got stuck.

### Trellis: Rules

One judge over an estate's standards. Vantage defines the standards, and
Trellis judges whether they hold (decision 4008). Its packs are the rules
that check a standard, kept as data: security, telemetry, build,
interfaces, catalog, access, alerts, delivery, and one that judges a Graft
program. Since v6.5.0, read on 2026-11-29, it installs the packs a
standard's edition pins, by version and hash, and runs each pack's
failing, passing, and no-data cases first; an edition that fails keeps
the one in force. Each verdict names the line it judges. Vantage is its
one store of exceptions: a waiver from any other store counts only with
an exception of the same end behind it. It ships built-in sets, the way a
cloud policy engine ships built-in initiatives: two today, baseline and
desks. A new estate is judged by the baseline set at its top scope until
its standard pins otherwise, and adopts, configures, or disables any set
there (decision 4008).
The same packs run on the board, by hand, and in a repository's pipeline, so
they cannot disagree. Every rule ships a failing, a passing, and a no-data
fixture. Exceptions carry a reason, an owner, and an end date. The
access pack judges access grants and how old each application's access
review is (decision 2001).

It scores rubrics (decision 4027): an estate's own weighted rubric,
read from the verdicts it already gives, scored on every refresh and kept
one a day. Each day's score says what moved and why (the estate, what
could be read, or the rubric) and ranks what to do next. It writes the
score to the catalog as assessments, in four lists other tools may write
too, with a scorecard per rubric.

Tending job: stake and fence. A rule on the board shows; the same rule in
a pipeline stops. Its build pack checks that a repository has an
instruction file, which is the first check of its soil.

It reads Azure Policy as a source that brings its own rules: Azure's
definitions, verdicts, and exemptions pass through, and Trellis never
judges an Azure resource again (decision 4004). One engine per property.
An exemption is now made from a Vantage exception, and counts only with
one behind it (decision 4008).

It is the suite's one judge (decision 4002). Its packs are an estate's
laws. It does not yet read a repository's own laws. It also judges the
map's six properties, and its rules reach one of them today (decisions
4005 and 4006). Each of its 99 rules still names one of the old pillars.

### Muster: Catalog, where the code is

Muster answers where the code is and what state it is in, on a forge or
on a machine. It was redgreen, and took the name at v3.0.0 (decisions 0017
and 5003). Read on 2026-11-23, at v3.1.0, in `orchard-suite/muster`.

It reads every repository, pipeline, deployment, and
issue on GitHub, GitLab, and Azure DevOps into Orrery, and has no pages of
its own. The health rules (only a failing pipeline turns a repository red,
and a repository that runs nothing stays quiet) and the four DORA measures
(deploy frequency, lead time, change failure rate, time to restore) are
calculated fields on the blueprints it offers, so Orrery is the board.
Restores come from Dispatch's incidents in the catalog. Decision 0004.
A fifth measure, rework rate, is owed (decision 4005).

It takes each machine's report through Tender, the suite's device agent,
at `/tender/v1/readers/muster`, behind the `device` door from platformkit.
A report holds names and counts, never a file's name or contents. Muster
writes it as `sw_checkout` records, one for each repository on each
machine, linked to the repository's record and to the machine's.
A checkout is private to the machine's person and the estate's admins.
Muster writes none until the estate sets that access rule. Each
repository's record carries `machines_with_unseen_work`: the machines
that hold work its forge has not seen. Muster's reader is the module
`github.com/orchard-suite/muster/reader`, at `reader/v1.0.0`, and Tender
carries it.

It takes only the `device` package from platformkit (decision 5003).
Otherwise it stays off the kit (decision 0004).

Tending job: sense, and prune. It writes each pipeline's median duration, 30-day
success rate, and a flaky flag, which is most of a repository's loop
number. The delivery measures are the guard on the other three. Its
checkouts show the stranded work a gardener lands or clears away.

### Dispatch: Health

The incident desk. Alertmanager's webhook, or anything that posts JSON,
opens incidents. Each has an owner, a state, and a timeline, and the desk
exports time to acknowledge and time to restore. After an incident is
resolved it holds a postmortem and its action items.

It is also the one place a product's notices go out from (decision 0015).
A product sends an event. Dispatch posts it to the channels that
subscribe to it, and tells the people, groups, and on-call chains it
names, through the apps they already have: chat, email, and text
messages. A person named in an event gets a chat from Dispatch's bot, one
to one. Every message is stored before it is sent, and keeps the answer
it got. A product keeps no chat or mail code of its own.

The product owns what a notice says, and Dispatch owns how it looks. A
product may send a brief with its event: a headline, where it applies,
when it is due, and a list of what changes. Dispatch draws it as a letter
or a chat card, so a new look is made once and every product gets it.
Orrery sends one with each approval it asks for (Dispatch v2.9.0, read on
2026-12-30).

It speaks as one bot today. Decision 0015 says it will speak as more than
one: a product whose readers are not the platform team gets a bot named
for the product. A sender cannot yet read how each of its deliveries
went. Both are owed (the roadmap).

Tending job: trace. An incident is a weed, and its postmortem is the
trace back to what caused it.

### Graft: Change

A request desk for software that already exists. A person reports a
problem or asks for a change, from Graft's page or from inside an
application. Graft answers with an explanation, a ticket, or a tested
change that is released.

Since v8.0.0 a request's ticket is a Vantage item, not a forge issue
(decision GRF-5007, read on 2026-11-28). Graft files it in the work kind
its repository's `vantage.yaml` names, before any change. It claims the
item while it works, writes each run's note on it, asks on it when it
needs a person, and moves it through the kind's states. Approvers answer
on the item, and a person retries or withdraws there; Vantage names who
wrote each note by their sign-in. Every commit names the item as
`Work: <item>`. Vantage never calls Graft: Graft reads the hub's change
feed by a sweep. A request filed before v8.0.0 keeps its forge issue
until it ends.

A request enters a lane: who is asking. A lane sets how much a request may
do with no person in the way. An admin names each lane's members in a
program file, with the repositories, their protected paths, and who
approves a plan. One agent investigates in a clone and holds no
credential. It takes the request as evidence, and checks each claim in it
against the code and its history. It writes a verdict and a plan in two
documents: a brief its approvers read in two minutes, and a build plan its
builder follows. In a lane whose plans wait, a
feature, or any change in behaviour, waits for the program's approvers,
and each answer they give is the plan's next round. The person who asked decides it only in a lane an admin marks to allow it. A second
agent builds the approved plan.

A machine judges the diff, not what the agent says about it. A clear
defect lands unasked only in a lane an admin marks, and only when a new
test fails without the fix, no test that was there is edited or deleted,
no protected path is touched, no dependency or data shape changes, and the
change is under a size limit. Graft lands the commits from its own
clone, watches the pipeline, and takes its commits back out past its last
round. Since v7.1.0 a landing runs the repository's check in a sandbox
with no key, on the exact tree that lands, and the runner signs the
landing proof the release pipeline checks first (read on 2026-11-28). A new feature ships switched off. It has no review gate of its own.

Since v6.6.0 a build lands only when its builder says it is finished and
each criterion of its plan is proven, by a test, a screenshot, or an
approver's waiver. A stage that fails stalls and keeps its work, and an
approver retries it on the same request. Only a green pipeline counts as
released. Graft keeps what each agent run spent, and writes each
request's spend to its catalog record by stage.

It reaches the forge and the agent runtime through adapters: GitHub and
GitLab, and one runtime. It reaches Vantage through a crossing of its
own, with its own key: an automation token pinned to one workspace that
signs in Graft's agent (Vantage 4.26.0). The template and the build-from-an-idea job that
decision 0009 removed are gone.

Decision 0060 makes Graft the desk for every kind of agent work. None of
it is built (read on 2026-12-01, at v8.2.0), and each part is on the
roadmap. An estate writes an agent template for each kind of agent: its
image, its tools, what it may reach, its budget, and who may hand it
work (decision GRF-5009). A person hands an item in a hub to a
template's agent, and Graft works it as it works a request. A run that
is not a change to a repository has no clone and no landing: it brings
evidence for each "done when" line, and a person accepts it. No
credential enters a sandbox. A gate inside Graft gives each tool call
its authority, as the person where a product already judges each person,
or as a narrow machine identity through the hub's tool door (decision
GRF-2009). Decision 1023 has a tool declared once, on a shelf in Graft's
config, by product and level. A template names tools from the shelf, a
tool on an MCP server is held by its tools' names, and Graft ships one
worker that takes an item of any kind with its person's tools. A command
line tool in a sandbox reaches a host its shelf tool names as the
person: the gate adds the pass, and the sandbox holds none. None of
this is built: a template writes each tool's product, scopes, paths, and
calls out in full (read on 2026-12-11, at v18.5.2). A run that waits for a person is suspended and resumes in the
same sandbox (decision GRF-1002). Orrery owes a catalog entry for each
template and each run, and Vantage owes the hand-off from an item's
page.

Tending job: fix. It is the hands that change a bed. It changes one
repository per request. It is also where the suite already bounds a
change: by size, by path, by plan, and by an undo (decision 4002), and
where a request is weighed before anything is built (decision 4003).

## Rootstock: the floor

Rootstock is the deploy tool and the environment tool the suite offers
(decision 0028). It answers no pillar, and nothing requires it: no member
needs it to run or to be deployed, and it needs no member to deploy
anything. That is what lets it deploy the suite itself. It works on the
forge, pipelines, builders, registries, and cloud an estate brings, and
hosts none of them.

It has three parts:

- `infra` plans and applies Terraform from an image of the project's
  commit, keeps an apply record beside each environment's state, and runs
  a drift job that puts back what the last apply set. It asks Orrery for
  approval when the estate runs it. Read on 2026-11-23, at v2.15.2, in its
  own repository.
- `dev` stands up an environment from one file, on a person's machine or
  in a cluster, through a controller in the cluster that keeps the
  cluster's record of environments. Read on 2026-11-23, at v4.12.0, in its
  own repository.
- The Rootstock hub, one per estate, owed. It shows the whole fleet: every landing
  zone, infrastructure environment, cluster, and application environment,
  the version each runs, the version ready, its runs, its drift, and the
  version of each shared module it runs. It reads the apply records and
  the controllers, and replaces neither. It serves one `/v1` API and the
  one web panel.

Rootstock creates greenhouses (decision 0070). A greenhouse is a cluster
where short-lived environments run: `infra` builds the cluster, and `dev`
stands up what runs in it. One such environment is a seedling. A
greenhouse is a word, never a kind of its own. The documents and the
Rootstock hub's panel use it, and the Rootstock hub and the catalog know
a greenhouse as a cluster. Commands and the API keep the word
environment, since they cover lasting environments too.

The two programs move into one repository, `orchard-suite/rootstock`,
each keeping its own version (the roadmap).

Tending job: sense, for the fleet. It also plants: it is the hands that
deploy the platform.

## Toolshed: the floor

Toolshed delivers tools to machines, as Rootstock delivers software to
environments (decision 0042). It answers one question: what may run on
an estate's machines, where it came from, and whether it is on every
machine that should have it. It answers no pillar, and nothing requires
it. Its hub is built to the suite architecture (decision 1007).

- **The shed file** is the estate's desired state. One reviewed file in
  the estate's own repository lists every admitted tool (plugin, skill,
  MCP server, CLI, image) with its source, its signer or forge project,
  and its version, and lists the packs. It replaces the recipes list of
  decision 5002.
- **A pack** is a signed lockfile of exact tools at exact digests for one
  kind of machine: a person's laptop, a headless agent host, a pipeline
  sandbox. It has a version and rings, a canary ring and then everyone. A
  tool goes into a pack only once a second person needs it.
- **The shed file is also the manifest of layers** (decision 0086). An
  entry names everything its people get: tools, a layer of instructions, a
  default persona, and its builders. `under:` says what an entry inherits
  from: another entry, the organization, or `chart`, as the org chart has
  it. The words of a layer stay in Vantage. Toolshed answers tools and
  layers together, for a person and for a builder, and refuses a file with
  a loop, a missing parent, or a layer with no text.
- **Intake** checks the strongest proof each source offers and records
  which. An estate that sets a signing key also re-signs everything it
  serves, through the pipeline kit's signing action. Everything is served
  from the estate's own registry, and the marketplace stays at one fixed
  address.
- **It installs nothing.** It renders each pack into the installers the
  estate already uses: device management and the harness's managed
  settings for laptops, the configuration tool for hosts, and a layer in
  the pipeline kit's base image for sandboxes. Tender reports what each
  machine really holds, and Trellis judges drift and proof.

Tending job: fence, for machines. It also plants: every tool on a machine
comes through the shed.

## The shed

Tending tools that are installed on a machine, not run as a service. They
are not members and do not take the membership test (decision 0007,
`seam.md`). Each is listed with the tending job it does. This list is the
suite's first pack in Toolshed's terms: the tools a person's machine
holds to tend an estate with the suite (decision 0042).

| Tool | What it is | Tending job |
| --- | --- | --- |
| climb | A CLI that improves one measured number in a repository, and keeps only real gains. | Stake and prune: it works against a fixed measurement. |
| Rudder | A desktop app that maps, scores, and tunes a repository's agent instruction files. | Soil: it ranks what to delete as well as what to add. |
| release-damnit | A release tool and a landing command with a commit check. | Fence and loop: every change lands the same way. |
| Observatory | A local dashboard of events from agents as they work. | Sense: one machine's agents, live. |
| platformkit | A library the members build on. Since v3.1.0 it holds the `device` package, the door a member puts in front of a device's posts (decision 5003). Every member, shed tool, and estate app takes it as a public module by version, and nothing vendors it ([[decision:ORC-5001]]). Since v3.19.0 it also holds `pagetops`, which opens each page a member lists, at two sizes, and fails a change that adds to a page's top ([[decision:ORC-4030]]). | Seed stock: the door, telemetry, and Annals client a new service starts with. |
| hedge | A CLI and an agent hook that keep an estate's names out of every repository that may not hold them, on every write, commit, push, and post, against a register the estate keeps private (decision 0024). | Fence: the seam itself, in the path of work. |
| pipelines | The pipeline kit, in `orchard-suite/pipelines`, built, at v2.0.0 (read 2026-11-29). One reusable workflow verifies the landing proof and cuts the version. Composite actions build and publish an image, a Go command line, and an agent plugin, and one action signs, attests, verifies, and tags. Whatever signs runs in the caller's own job, so a signature names the repository that built it. Every member calls it at a major version, and an estate may (decision 5004). | Fence and loop: every pipeline has one shape, and a release waits only for what its class needs. |
| Caliper | The architecture analyzer, in `orchard-suite/caliper`. Its shell is built, at v0.0.1 (read 2026-12-29): the program, its check, and its release. It measures nothing yet, and all of what follows is owed (decision 0083). A command line program with an agent interface. It runs on a working tree and in the pipeline on the tree that lands. It keeps one graph of facts about a repository: its packages, modules, files, symbols, and Terraform roots, the links between them, what changed and what changes together, what the bed's own linters and scanners found, what the tests covered, and who owns each part. A few readers of its own are fast. The rest read standard files that a tool the bed brings wrote, so it builds no rule engine and no indexer for a language. It runs the bed's own structure laws, and its gate fails on a violation that was not there before, whatever the count (decision 4025). It draws what it finds as pictures, any of them at two commits side by side, and pushes them and its map into a system's documents in Vantage. It carries a method an agent follows to judge a structure, which proposes and never gates a change. It also carries a method an agent follows to read code for security flaws, which must prove each claim and never gates a change (decision 0083, point 20). It ships no rule, gives no score, nothing requires it, and it writes no reader for Python. | Fence and sense: a bed's structure laws, and the shape they keep. |
| Tender | The suite's one device agent, in `orchard-suite/tender`, built, at v0.0.6 (read 2026-11-24). It runs as the person and carries Muster's reader and Vantage's (v0.0.28, read 2026-12-30), and owes an agent-tooling reader that reports to Toolshed (decision 0042). Each reader stays off until the estate gives it an address. It asks a member before it posts, signs each post with the device certificate's key from the operating system's store, saves its place, and sends again after a failure. An estate with no device management enrolls a machine by sign-in with a step-ca authority, and Tender renews only a certificate it enrolled. It never updates itself (decisions 0018 and 5003). | Sense: what exists only on a machine. |

## What is not a member

These are built by the same hands but are not suite apps. They are tools,
side projects, or apps that use the suite. Some of them are in the shed
above; the shed is a list of tending tools, not a kind of membership.

| Tool | Why it stays out |
| --- | --- |
| platformkit | A library, not a service. Annals, Dispatch, Graft, My Apps, Tally, and Trellis build on it at v3.19, and Muster at v3.17 (read on 2026-12-30). Orrery and Vantage run its `pagetops` command in their own checks. In the shed. |
| ui | A library of parts for a member's web pages: the grid, and Sprout's panel. Orrery builds on it at v0.1.5 and Vantage at v0.1.4 (read on 2026-12-31). |
| hedge | A guard installed on a machine, not a service. In the shed. |
| release-damnit | A release tool for one way of working, not a platform service. In the shed. |
| climb, Rudder, Observatory | Installed tools, not services. In the shed. |
| Tender | An agent installed on a machine, not a service. In the shed (decisions 0018 and 5003). |
| Ion | Archived. It was an agent runtime; Graft now drives Claude Code. An estate brings its own runtime (decision 0009). |
| SlopDrop | A personal hand-off box. |
| cli-proxmox | A CLI for one hypervisor. |
| posture | Retired. Its rules are Trellis's security pack. |

An estate's own apps, such as a household assistant or a household portal,
consume the suite. They are never members.
