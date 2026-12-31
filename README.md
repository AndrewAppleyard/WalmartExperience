# WPD and Plugin Manager: Engineering Decisions and Troubleshooting

**Basis:** current source and recorded development history  
**Purpose:** explain the architecture, trade-offs, debugging work, and lessons behind the application.

This document combines recorded project decisions, verified source behavior, and
engineering rationale derived from that source. It is not a verbatim development
diary or an exhaustive history of every plugin. Where an original motive or a
production result was not recorded, neither is invented.

The [architecture graph](WPD-System-Design.html) is a conceptual overview.
The [WPD operating notes](WPD.me) describe implementation scope in more detail.
This record explains **why** the boundaries and safeguards exist.

## Contents

- [Project context](#project-context)
- [Architecture and data decisions](#architecture-and-data-decisions)
- [Execution and integration decisions](#execution-and-integration-decisions)
- [Interface and deployment decisions](#interface-and-deployment-decisions)
- [Troubleshooting history](#troubleshooting-history)
- [Operational troubleshooting guide](#operational-troubleshooting-guide)
- [Verification strategy](#verification-strategy)
- [Limitations and interview discussion](#limitations-and-interview-discussion)

## Project context

The application started as a shared interface for operational Python tools:
report generation, CSV/Excel processing, PDF preparation, Inspire workflows,
shipping, and printer submission. WPD adds reusable visual workflows without
requiring those existing tools to be rewritten first.


The first executable WPD slice is deliberately bounded:

```text
CSV upload or manually triggered directory collection
  -> job workspace and input preservation
  -> one Inspire invocation
  -> verified PDF
  -> acknowledged printer Hold submission
  -> retained artifacts, diagnostics, and run manifest
```

Inspire remains an external licensed dependency. Current print delivery still
uses the existing RPD-host/Fiery bridge. Existing plugins have capabilities that
are not yet executable as general WPD modules.

## Architecture and data decisions

### D01. Use a modular monolith instead of an immediate microservice split

- **Problem:** the growing project needed clearer boundaries, but its features
  shared authentication, files, operators, and deployment.
- **Decision:** retain one application/workspace and isolate WPD in its own
  package, API, model, persistence layer, runtime, and browser assets.
- **Reason:** this preserves navigation and working integrations while avoiding
  distributed deployment, service discovery, and cross-service coordination
  before they solve an actual operating problem.
- **Trade-off:** process-level failures and resource contention remain shared.
  Separate workers are a later deployment boundary, not a prerequisite for
  separating responsibilities in code.

Evidence: [application host](../app.py), [WPD package](../wpd/), [architecture notes](WPD.me).

### D02. Keep Python/FastAPI on the backend and a browser-based interface

- **Decision:** use the existing Python ecosystem for integration work, FastAPI
  for HTTP routes, Pydantic for contracts, and JavaScript/HTML/CSS for the UI.
- **Rationale:** Python already connects the project's data, document, Windows,
  and external-process tooling. A browser keeps the operator experience separate
  from the machine that actually accesses files, runs Inspire, or submits jobs.
- **Trade-off:** browser login does not supply a Windows execution identity.
  Blocking integrations also require deliberate background execution rather
  than running long operations directly in request handling.

Evidence: [launcher](../launcher.py), [application routes](../app.py), [browser application](../static/js/app.js).

### D03. Distinguish workflows, modules, jobs, and artifacts

- **Workflow:** a reusable graph describing recurring work.
- **Module:** one configured step, reusable through the module library.
- **Job:** one execution of a particular workflow revision.
- **Artifact:** an input, intermediate result, output, or diagnostic belonging to a job.

This avoids designing workflows around a different hardcoded input filename
every day. It also makes job-specific evidence separate from editable definitions.
Adding a library module embeds a snapshot; later library changes do not silently
alter workflows that already use it.

Evidence: [graph models](../wpd/models.py), [store](../wpd/store.py), [runtime](../wpd/runtime.py).

### D04. Treat workflow configuration as typed data

- **Decision:** use typed module configuration rather than accepting arbitrary
  dictionaries or command strings.
- **Reason:** schema validation catches invalid values, unknown fields, and
  structural mistakes before execution. The designer uses those contracts to
  build settings controls.
- **Graph checks:** valid node/port references, compatible artifact types,
  single producers per input, missing connections, duplicate edges, and cycles.
- **Trade-off:** schema-valid configuration is not proof of device capability,
  file accessibility, or executable adapter support.

Evidence: [configuration schemas](../wpd/configuration.py), [graph validation](../wpd/models.py).

### D05. Save immutable revisions and publish an explicit revision

- **Problem:** editing a workflow should not change an already approved recipe
  or silently overwrite another operator's changes.
- **Decision:** append workflow revisions, compare the caller's expected revision,
  and acquire a SQLite write lock before reading/updating the workflow head.
  Publication pins one saved revision.
- **Result:** Save and Publish are different operations. Saving a later draft
  does not update the executable plugin card; republishing does.
- **Trade-off:** users must resolve save conflicts explicitly. Unpublishing
  prevents new runs but does not cancel jobs already accepted.

Evidence: [store transactions and publications](../wpd/store.py), [publication API](../wpd/api.py).

### D06. Use host-local SQLite for definitions, not as a shared network database

- **Decision:** store revisions, reusable modules, publications, and simulation
  history in a local SQLite database.
- **Reason:** it gives the initial single-host application transactional storage
  without another database service.
- **Boundary:** directory claims coordinate file intake across hosts; they do not
  make two independent SQLite databases a synchronized control plane.
- **Trade-off:** active job/session state remains partly in memory. The current
  design is not a durable multi-node scheduler or a general distributed queue.

For migration, stop the relevant instances and transfer a consistent database
backup to the destination's local data directory. Do not share live SQLite over SMB.

Evidence: [hosting configuration](../wpd/hosting.py), [store](../wpd/store.py), [in-memory application state](../app.py).

### D07. Preserve the meaning of older definitions

- **Decision:** migrate recognized legacy configuration on read while leaving old
  saved revisions unchanged. Reject unknown versions/fields explicitly.
- **Examples:** an old single-file source is not silently broadened into a watched
  folder; a named Inspire parameter is not reinterpreted as an input-module name;
  an archive destination retains file-copy semantics.
- **Reason:** a cleaner UI must not change production intent behind the operator's back.
- **Trade-off:** compatibility notices and explicit conversion/reset actions add
  some UI complexity, but make changes intentional and reviewable.

Evidence: [configuration migration](../wpd/configuration.py), [designer compatibility handling](../static/wpd/studio.js).

## Execution and integration decisions

### D08. Separate simulation from live execution

- **Decision:** simulation creates a symbolic plan without polling directories,
  reading/merging job documents, invoking production Inspire, or printing.
- **Reason:** operators need to check graph/configuration correctness without
  triggering external side effects.
- **Live gate:** publishing validates a narrower executable shape. Unsupported
  features fail explicitly instead of being silently ignored.
- **Trade-off:** a workflow can be valid for design/simulation but not publishable.
  That distinction must remain clear in errors and documentation.

The WFD help viewer is a separate, explicit CLI inspection action. It is not a
simulation and may use an Inspire license even though it does not request production.

Evidence: [simulation plans](../wpd/store.py), [live preflight](../wpd/runtime.py), [WFD inspection](../wpd/inspire.py).

### D09. Deliver a supervised vertical slice before unattended automation

- **Decision:** first wire one CSV, one Inspire input/pass, one PDF, and one Hold
  submission into the existing plugin runner.
- **Reason:** this tests the contracts between intake, composition, artifacts,
  logging, and delivery before adding scheduling or a general execution engine.
- **Trade-off:** the current runner is intentionally restrictive. It does not
  execute arbitrary graph branches, Python steps, multiple composition passes,
  upstream media tickets, chapters, or trailers.

The plugin manager exposes two input modes: upload a CSV or explicitly collect
one CSV from the configured directory. A configured poll interval does not
install an unattended watcher.

Evidence: [runtime support checks](../wpd/runtime.py), [plugin execution integration](../app.py).

### D10. Claim directory inputs before processing

- **Problem:** two approved hosts could find the same file and submit duplicate work.
- **Decision:** create an exclusive file-version claim in a shared `.wpd-claims`
  directory before copying/processing. The fingerprint includes relative path,
  file size, and modification time. Recheck size/time after the copy.
- **Reason:** an exclusive create is a simple coordination mechanism when both
  hosts use the same underlying source directory and filesystem semantics.
- **Trade-off:** this is not exactly-once processing. Different folder roots,
  changed file versions, late sender writes, storage behavior, or manual uploads
  can invalidate assumptions or create separate jobs.

Claims are retained after failures. A copying-stop interval is a heuristic, not
proof that a sender has finished forever. Producer-ready manifests or an atomic
handoff are stronger choices for future unattended ingestion.

Evidence: [CSV collection](../wpd/runtime.py), [concurrent-claim regression tests](../web/test_wpd_runtime.py).

### D11. Create job evidence before invoking integrations

- **Decision:** allocate a job ID/workspace, preserve inputs, and record workflow
  snapshot, actor, host, stage status, and outputs.
- **Reason:** an operator should be able to reconstruct what was attempted even
  when the browser is closed or a later step fails.
- **Implementation:** reuse `RunLogContext` and existing job-folder organization;
  write CLI diagnostics and update `run.json` through temporary-file replacement.
- **Trade-off:** a file manifest is not a transactional job/event database.
  Updating a manifest and a shared claim is not one atomic transaction. A crash
  can leave the last checkpoint or mismatched evidence requiring review.

Evidence: [run logging](../utils/run_log_util.py), [folder organization](../utils/file_util.py), [runtime checkpoints](../wpd/runtime.py).

### D12. Verify composition output instead of trusting process completion

- **Decision:** invoke the configured CLI with an argument list, a job-specific
  working directory, a timeout, and captured stdout/stderr.
- **Success requires:** a zero exit code, the declared output file, and a readable,
  nonempty, non-password-blocked PDF.
- **Reason:** an executable returning or a file existing is not sufficient proof
  that a usable document was produced.
- **Trade-off:** structural PDF checks do not prove document content, pagination,
  addresses, or print correctness. Representative output needs acceptance testing.

The current adapter uses the existing `-difMODULE ... -e PDF -f ...` command shape
and the WFD's default PDF export. It does not guess the syntax for other export modes.

Evidence: [composition adapter](../wpd/runtime.py), [existing Inspire utilities](../utils/inspire_util.py).

### D13. Distinguish submission acknowledgement from physical completion

- **Decision:** submit to Hold and require a real queue-entry acknowledgement.
  Record ambiguous submission failures separately; do not retry automatically.
- **Reason:** the remote system may have accepted a job even if the caller loses
  the response. Blind retry can create duplicate prints.
- **Trade-off:** an operator must reconcile uncertain results against the actual
  queue. An acknowledgement still does not prove that the PDF was fetched,
  rendered, physically printed, or correctly finished.

The same principle applies to shipment creation: a timeout/server error is not
proof that no label or shipment exists.

Evidence: [strict Fiery acknowledgement](../utils/fiery_util.py), [runtime submission states](../wpd/runtime.py).

### D14. Reuse verified adapters without carrying hidden defaults forward

- **Decision:** preserve the existing print bridge and legacy plugin behavior;
  add opt-in strict acknowledgement and minimal-settings behavior for WPD.
- **Reason:** a broad rewrite would risk workflows already used operationally.
  WPD's catalog-only UI should not quietly inject physical stock attributes or
  set offsets that the operator never selected.
- **Trade-off:** the bridge remains an external dependency, and device-specific
  behavior still requires qualification. A printer name in configuration is not
  automatic capability discovery.

Existing Duplex behavior is reused rather than guessing a new edge-binding
mapping. General ticket/media/chapter support remains a separate adapter task.

Evidence: [Fiery/JDF helpers](../utils/fiery_util.py), [bridge client](../utils/rpd_client.py), [printer regression tests](../web/test_fiery_trailer.py).

### D15. Resolve recurring job identity at execution time

- **Problem:** monthly job numbers change while the business job description stays stable.
- **Decision:** save the selected job description and resolve it against the current
  workbook when a live run executes. Do not reuse the number displayed last month.
- **Reason:** reusable workflows should not need a monthly edit to stay associated
  with the same recurring work.
- **Trade-off:** workbook access, valid period selection, and unambiguous descriptions
  become execution dependencies. Missing/invalid reference data must stop the job.

Evidence: [monthly job utilities](../utils/job_ticket_util.py), [runtime identity resolution](../wpd/runtime.py), [ticket-cache tests](../web/test_job_ticket_cache.py).

### D16. Migrate shipping behind an adapter, preserving useful output contracts

- **Decision:** introduce a FedEx client with explicit environment selection,
  token caching, pre-batch authentication, service mapping, and label/tracking outputs.
- **Reason:** replacing the integration does not require simultaneously changing
  all downstream tracking/report consumers.
- **Failure policy:** validate before shipment requests where possible, retain
  successful labels/tracking from partial batches, and surface failures.
- **Trade-off:** sandbox tests and mocked payload tests do not qualify production
  shipping. Service-code meanings and territory/customs rules are business contracts,
  not values to infer from convenient defaults.

Related regression coverage treats postal codes as strings, separates territorial
shipping rules, and identifies Canadian rows requiring manual handling rather
than sending them through an incompatible automated path. Those are source-backed
regression cases, not a claim that every historical shipping incident is recorded here.

Evidence: [FedEx adapter](../utils/fedex_client.py), [FedEx tests](../web/test_fedex_client.py), [CMI shipping regression](../web/test_cmi_check_pull_part2.py).

## Interface and deployment decisions

### D17. Optimize configuration for operators, not internal schema terminology

- **Decision:** use modal settings with Apply/Cancel, task-oriented tabs, dropdowns,
  concrete filename examples, contextual help, and progressively disclosed details.
- **Reason:** exposing every schema field directly made the interface an information
  dump and encouraged mistakes with extensions, identifiers, grouping, and media.
- **Examples:** hide generated pass/connector IDs; show Inspire output modules inside
  Outputs; auto-load monthly jobs; separate Trailer page; place chapter settings
  below Duplex/Simplex; prefer paper catalog names over repeated physical settings.
- **Trade-off:** simpler forms must preserve legacy values and offer explicit
  conversion/reset actions. Hiding an editor is not permission to discard its value.

Evidence: [operator forms](../static/wpd/studio.js), [configuration contracts](../wpd/configuration.py).

### D18. Separate canvas navigation from workflow mutations

- **Decision:** pan/zoom without marking the workflow dirty; persist node positions
  and sizes; snap compatible connections and support rewiring/removal.
- **Reason:** accidental state changes, oversized hit targets, and ambiguous drag
  behavior make a visual editor difficult to trust.
- **Interaction rules:** drag a library item to add; click a placed node to edit;
  resize proportionally; provide direct delete and keyboard equivalents.
- **Trade-off:** pointer gestures require explicit cancellation and coordinate
  handling, especially at different zoom levels and across modal boundaries.

Evidence: [canvas event handling](../static/wpd/studio.js), [canvas styles](../static/wpd/studio.css).

### D19. Use browser-local draft recovery instead of an unwanted close warning

- **Constraint:** a web page cannot replace the browser's native close warning
  with an arbitrary custom Save/Discard dialog during window shutdown.
- **Decision:** use snapshot-based dirty detection, continuously preserve local
  drafts, and offer Save/Discard/Review on the next visit. Keep custom discard
  confirmation for navigation the application controls.
- **Reason:** this meets the desired close behavior without pretending the browser
  guarantees a custom shutdown interaction.
- **Trade-off:** browser-local recovery is not server backup. It is scoped by user
  and browser/site, can fail due to storage restrictions, and is not a full
  multi-tab draft store.

Recovery ownership and last-written tracking prevent clean or unchanged older
tabs from erasing/replacing a newer draft. Saved-revision conflicts still apply
when recovering and saving.

Evidence: [recovery implementation](../static/wpd/studio.js), [documented recovery behavior](WPD.me).

### D20. Make host approval explicit; keep it separate from identity

- **Decision:** approve the workstation and destination server through configuration,
  retaining explicit environment overrides and rejecting invalid host lists.
- **Reason:** local integration work is useful, but a code copy should not
  automatically authorize execution on every machine where it starts.
- **Identity boundary:** the app's sign-in controls application access; the Windows
  account running Python controls shares, CLI, and bridge access.
- **Trade-off:** a hostname allowlist is a deployment guard, not a substitute for
  OS permissions, TLS, firewall policy, least privilege, or managed credentials.

Recreate the virtual environment on the destination instead of copying a
machine-specific environment. Start from the project root because some existing
configuration paths are relative. Restart the launcher after backend/config changes.

Evidence: [host checks](../wpd/hosting.py), [launcher](../launcher.py), [configuration loader](../utils/config.py).

## Troubleshooting history

These are reconstructed cases supported by the recorded work and current source.
They distinguish a confirmed code defect from a suspected explanation or an
environmental issue that still needed external verification.

### T01. Updated module forms still appeared to be the old version

- **Symptom:** typed extensions and missing WFD/monthly-job controls were reported
  after redesigned forms had been added.
- **Investigation:** compare the source UI with the launcher/main-page asset
  versioning path. WPD served plain HTML with unversioned script/style URLs.
- **Confirmed gap:** WPD had not participated in the main application's versioning.
  The user's live localhost instance was not reachable during that investigation,
  so the exact stale response was not captured.
- **Correction:** inject the live launcher version plus each asset's modification
  time into JS/CSS URLs, and serve WPD HTML with `Cache-Control: no-store`.
- **Verification:** check placeholder substitution, response headers, launcher
  changes, and independent JS/CSS timestamp changes.
- **Lesson:** fix the resource-delivery path, not just the visible form.
  Asset refresh cannot reload Python already running with old backend code.

Evidence: [designer response](../wpd/api.py), [asset regression test](../web/test_wpd.py).

### T02. Settings closed after dragging from inside the modal to outside

- **Symptom:** releasing the mouse outside dismissed the settings unexpectedly.
- **Cause:** the click handler checked the final target/coordinates without
  tracking where the pointer gesture began.
- **Correction:** require the same gesture to start and end on the backdrop.
  Clear gesture state on cancellation and close.
- **Verification:** inside-to-outside, outside-to-inside, direct outside clicks,
  scrollbar drags, Escape, and explicit Cancel/close actions.
- **Lesson:** infer intent from a gesture lifecycle, not only its final event.

Evidence: [dialog pointer handling](../static/wpd/studio.js).

### T03. Closing the browser produced unwanted warnings or risked draft loss

- **Investigation:** separate actual definition edits from view-only operations and
  compare snapshots instead of relying on a sticky "changed" flag.
- **Correction:** remove the unwanted native-close path, retain local draft recovery,
  and expose storage errors. Protect newer drafts from stale-tab cleanup.
- **Verification:** reverse an edit, reopen a draft, save/discard/review, simulate
  storage errors, preserve malformed recovery data, and exercise revision conflicts.
- **Lesson:** browser lifecycle limitations must shape the recovery design.
  Recovery failures should not look like a successful save.

Evidence: [draft persistence](../static/wpd/studio.js), [recovery operating notes](WPD.me).

### T04. Canvas navigation and connections felt unreliable

- **Symptoms:** an off-center empty state, unwanted focus highlighting/scrollbars,
  difficult arrow attachment, and no intuitive way to move an incoming connection.
- **Correction:** center from the actual viewport, reveal canvas scrollbars only
  near their edges, use screen-space snapping, and distinguish rewiring from clicking.
- **Verification:** zoomed snapping, keyboard connections, invalid/occupied/cyclic
  drops, cancellation, connection persistence, and proportional resizing.
- **Lesson:** an editor must preserve graph validity while making pointer behavior
  predictable; usability fixes need graph-level regression checks.

Evidence: [canvas implementation](../static/wpd/studio.js), [graph validation tests](../web/test_wpd.py).

### T05. Monthly job selection and WFD discovery were not obvious or usable

- **Contributing issues:** explicit monthly-load actions were easy to miss,
  inspection was not prominent, and host restrictions could be mistaken for a
  missing UI feature. Stale assets were another possible contributor.
- **Correction:** auto-load monthly choices with visible Retry/Refresh, preserve
  saved selection on failure, and expose View WFD fields with explicit errors.
  Parse the supplied R12 help format rather than inventing discovery results.
- **Verification:** mocked workbook/help responses, saved selection preservation,
  untyped CLI fields, diagnostics, inspection timeouts, and host/role checks.
- **Lesson:** availability, discoverability, and authorization are different failure
  classes. Each needs a useful explanation.

Evidence: [operator forms](../static/wpd/studio.js), [help parser](../wpd/inspire.py), [inspection tests](../web/test_wpd.py).

### T06. Local WFD inspection was blocked by the original server-only rule

- **Symptom:** the approved-host error prevented local inspection.
- **Investigation:** the route deliberately enforced the original deployment rule;
  having equivalent Windows access did not change that policy.
- **Correction after scope approval:** support an explicit two-host configuration
  rather than silently bypassing host checks.
- **Verification:** approved short/FQDN names, other hosts, environment precedence,
  invalid configuration, and guarded API access.
- **Lesson:** distinguish a policy rejection from a broken integration.
  Approval still does not prove licensing, connectivity, or service-account access.

Evidence: [hosting](../wpd/hosting.py), [host tests](../web/test_wpd_runtime.py).

### T07. FedEx worked in the browser but Python could not resolve the sandbox

- **Observed:** Python's sandbox DNS/network request failed before reaching FedEx.
  A browser request reached the endpoint and returned a method error.
- **Investigation:** opening an OAuth URL in a browser sends GET, while token
  creation uses POST. Windows had proxy auto-configuration; Python Requests
  was not using that browser/PAC path automatically.
- **Correction:** preflight authentication once before processing rows and expose
  DNS/proxy errors. Support an approved HTTPS proxy through existing environment
  behavior or explicit FedEx-client configuration.
- **Unresolved boundary:** endpoint reachability in the browser did not validate
  API credentials or prove a successful live shipment.
- **Lesson:** diagnose transport, HTTP method, authentication, and business payload
  separately. A PAC script URL is not the proxy server URL.

Do not switch to production, hardcode an endpoint IP, or disable TLS verification
to work around sandbox connectivity.

Evidence: [FedEx client](../utils/fedex_client.py), [network guidance](README.me), [preflight/proxy tests](../web/test_fedex_client.py).

### T08. Simulated success could be mistaken for an operational workflow

- **Symptom:** a configured CSV-to-PDF-to-printer graph looked complete, but the
  original WPD version only generated symbolic plans.
- **Resolution:** explain the execution gap, then add a separate published,
  supervised runtime instead of quietly turning Simulate into a live action.
- **Verification:** publishing starts no work; execution selects the pinned
  revision; unsupported features fail before external calls; queue acknowledgements
  and run evidence are retained.
- **Lesson:** a realistic-looking UI is not evidence that integrations execute.
  Make the side-effect boundary explicit.

Evidence: [simulation](../wpd/store.py), [publication/runtime API](../wpd/api.py), [runtime tests](../web/test_wpd_runtime.py).

## Operational troubleshooting guide

The following checks are a runbook, not claims that every listed failure occurred.
Start with evidence collection; do not use repeated printing/shipping as a diagnostic.

| Symptom | Check first | Safe next action |
| --- | --- | --- |
| Old UI after an update | Launcher restart, WPD asset query versions, running process/port | Restart the intended instance, then reload; do not assume a refresh updates Python |
| WPD unavailable / host rejected | Current host, approved list, environment overrides, local storage permissions | Correct the approved configuration or permissions; retain explicit rejection for other hosts |
| CSV is not collected | Input source mode, path visibility, extension/filter, copying-stop interval, existing claim | Confirm the producer is finished and inspect the claim; do not blanket-delete claims |
| No jobs appear automatically | Current mode is manual collection, not an installed watcher | Use Run once; do not describe the poll interval as active scheduling |
| WFD help fails | Absolute path, configured CLI, executing identity, license availability, returned diagnostics | Use the explicit help inspection and preserve its output |
| Publish is rejected | Saved revision, exact supported shape, legacy overrides, default PDF-export requirement | Address the specific validation error; do not bypass unsupported settings |
| Inspire fails or times out | `inspire_stdout.txt`, `inspire_stderr.txt`, paths, job working directory | Resolve the composition failure before any delivery attempt |
| PDF missing, empty, or invalid | Exit code and declared output path, PDF access/page count | Stop; validate the real output instead of substituting an empty/synthetic PDF |
| Monthly job missing | Current workbook period, accessibility, exact saved description | Fix the lookup; do not silently substitute another job or last month's number |
| Printer status unknown | `run.json`, queue-entry evidence, actual Hold queue, bridge logs | Reconcile before retrying; failure to receive a response is not proof of rejection |
| Wrong paper, sides, or finishing | Saved profile, actual JDF, catalog preset, legacy overrides, selected device | Compare the settings actually sent; use a controlled Hold qualification job |
| Output path changed after submission | Queue-number folder organization and server-returned file list | Use the remapped output paths; do not assume the initial folder name is final |
| FedEx connection/authentication fails | DNS, outbound HTTPS, approved proxy, environment, OAuth response | Separate connectivity from credential rejection; stop before row submission |
| Partial shipping batch | Saved successful labels, tracking workbook, failed row details, carrier transaction IDs | Reconcile uncertain shipments; do not rerun successful rows as a whole batch |
| Job disappears after restart | In-memory monitoring versus durable files/manifests | Inspect the retained workspace and external queue; do not assume automatic resume |
| Service works differently from an interactive launch | Windows identity, working directory, inherited environment, shares/CLI/license access | Verify the actual service context instead of relying on the browser user's access |

### Read-only evidence to collect

Use the executing host and sanitize logs before sharing them:

```powershell
hostname
whoami
Get-Location
.\venv\Scripts\python.exe --version
```

For the sandbox connectivity issue:

```powershell
Resolve-DnsName apis-sandbox.fedex.com
Test-NetConnection apis-sandbox.fedex.com -Port 443
```

A direct connection test does not prove that an approved proxy path works.
Inspect HTTP response details separately. Never include API keys, passwords,
tokens, customer documents, recipient addresses, account numbers, or internal
infrastructure details in an interview sample or public troubleshooting report.

## Verification strategy

### Test contracts and orchestration without real external side effects

Use temporary stores/workspaces, fake workbooks, and mocked subprocess, network,
printer, and carrier responses.

| Area | Evidence |
| --- | --- |
| Typed graphs, revisions, migrations, simulation safety, WFD help | [WPD tests](../web/test_wpd.py) |
| Claims, pinned publication, invalid uploads, runtime failures, strict acknowledgements | [runtime tests](../web/test_wpd_runtime.py) |
| JDF/media/trailer behavior and legacy upload compatibility | [Fiery tests](../web/test_fiery_trailer.py), [raw upload tests](../web/test_raw_pdf_printer_upload.py) |
| Existing PRISMA source integration | [PRISMA tests](../web/test_prisma_jobs.py) |
| Shipping payloads, territory rules, auth preflight, token reuse, proxy configuration | [FedEx tests](../web/test_fedex_client.py) |
| Postal-code preservation and manual-country handling | [CMI regression](../web/test_cmi_check_pull_part2.py) |
| Reference data and cached ticket behavior | [ticket-cache tests](../web/test_job_ticket_cache.py) |

Example focused commands, from the project root:

```powershell
node --check .\static\wpd\studio.js
node --check .\static\js\app.js
.\venv\Scripts\python.exe -m pytest web\test_wpd.py web\test_wpd_runtime.py -q
.\venv\Scripts\python.exe -m pytest web\test_fiery_trailer.py web\test_raw_pdf_printer_upload.py web\test_prisma_jobs.py -q
.\venv\Scripts\python.exe -m pytest web\test_fedex_client.py web\test_cmi_check_pull_part2.py web\test_job_ticket_cache.py -q
```

Review test setup before running broader suites: historical integration utilities
and environment dependencies are not interchangeable with isolated unit tests.
No tests or production integrations were executed merely to write this record.

### Browser checks cover behavior that backend tests cannot

The WPD work included isolated browser checks of drag/drop, zoomed snapping,
resizing, modal gesture boundaries, recovery, dropdown controls, monthly-job
loading, publication, upload/directory source selection, downloads after folder
renaming, and no-input/deduplication behavior.

These browser checks were performed during development; they are not all
checked-in automated Playwright regression tests. Hardware calls were mocked
for the isolated end-to-end execution checks.

### Device qualification is a separate test tier

Before calling a workflow production-ready, verify:

1. The actual host/service account, license, share access, and configured executables.
2. Representative data and the generated document's content and pagination.
3. Hold submission, queue visibility, document fetch/rendering, paper, sides, and finishing.
4. Network/process interruption, uncertain acknowledgement, and manual reconciliation.
5. Backup/restore, retained evidence, migration, and operator acceptance.
6. Carrier sandbox results before approved production labels or shipments.

Mock success does not establish device correctness. A queue receipt does not
establish physical completion. A passing test count is evidence of covered
cases, not proof of complete vendor parity.

## Limitations and interview discussion

### Deliberate boundaries to explain honestly

- The application is a modular monolith, not a microservice deployment.
- Workflow definitions are revisioned, but the active runner is not a durable
  distributed scheduler with leases and automatic restart recovery.
- Shared input claims reduce duplicate collection; they do not guarantee
  exactly-once external side effects.
- Browser drafts and in-memory sessions/jobs have different durability from
  server-side workflow definitions and file manifests.
- Richer designer options are not all supported by the initial live runner.
- The hostname guard and current roles are useful controls, not a claim of
  comprehensive enterprise identity/authorization hardening.
- Registered Python workflow steps, unattended intake, generalized branching,
  device completion monitoring, and broader print-profile execution require
  additional implementation and qualification.
- The current bridge, licensed Inspire runtime, and external printer/carrier
  systems remain dependencies.

### Useful interview narratives

**Incremental modernization:** preserving working plugins while introducing
explicit module/API/data boundaries reduced migration risk without requiring
an immediate platform rewrite.

**Correctness under side effects:** uncertain print/shipping acknowledgements
were treated as a reconciliation problem, not an excuse for automatic retries.

**Versioning and reproducibility:** immutable definitions, optimistic concurrency,
pinned publications, and job snapshots make it possible to explain which recipe
was actually used.

**Root-cause debugging:** the stale-form problem required tracing HTML/asset
delivery; the FedEx problem required separating browser proxy behavior from Python
networking rather than changing valid business code blindly.

**Human-centered engineering:** simplifying terminology and controls was balanced
against compatibility so a cleaner interface did not silently change existing jobs.

When presenting this project, describe what you personally built, explain which
behaviors have production evidence, and separate measured outcomes from goals.
Do not claim completed vendor replacement, savings, throughput, uptime, or
production qualification without supporting measurements and approval to share them.

---<img width="1600" height="1080" alt="WPD-System-Architecture (1)" src="https://github.com/user-attachments/assets/e0c3e2e3-b88b-4192-bec7-8f315ea4eece" />

