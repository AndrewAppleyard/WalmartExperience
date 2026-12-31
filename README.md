# WPD: Look into architecture and design decisions from of my time at Walmart

**Basis:** current source and recorded development history  
**Purpose:** explain the architecture, trade-offs, debugging work, and lessons behind the application.

---<img width="1600" height="1080" alt="WPD-System-Architecture (1)" src="https://github.com/user-attachments/assets/e0c3e2e3-b88b-4192-bec7-8f315ea4eece" />

This document combines recorded project decisions, verified source behavior, and
engineering rationale derived from that source.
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
uses the existing RPD-host/Fiery bridge.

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

## Limitations

### Deliberate boundaries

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
- The current bridge, licensed Inspire runtime, and external printer/carrier
  systems remain dependencies.
