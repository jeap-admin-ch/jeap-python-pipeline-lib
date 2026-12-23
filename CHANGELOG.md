# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/), and this project adheres
to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

Note: Please keep [publiccode.yml](publiccode.yml) in sync with this file.

## [2.1.0] - 2026-12-23

### Added

- Documentation content validation: the front matter key `hide_table_of_contents` is allowed, so an uploaded page
  can be published without a table of contents. Its value must be `true` or `false` (any case, quoted or not);
  anything else is an `INVALID_FRONT_MATTER_VALUE`. The jEAP doc service keeps the key from 8.3.0.

## [2.0.0] - 2026-12-04

### Removed

- Remedy support: Remedy change requests are no longer created for deployments, the Deployment Log provides the
  traceability of deployments.
  - Removed the `remedy_operations` module with `create_change_request_in_remedy` and
    `get_change_request_id_from_response`.
  - Removed the `remedy_change_id` parameter from `create_deployment_json` and `create_undeployment_json`, and from the
    `Deployment` and `Undeployment` models. Deployment and undeployment requests no longer contain `remedyChangeId`.
    Callers passing `remedy_change_id` (positionally or by keyword) must drop the argument.

## [1.15.0] - 2026-12-03

### Added

- `send_dispatch_event`: optional `extra_client_payload` to add fields to the dispatch client payload.

### Fixed

- License check script: removed the no-op `--partial-match` flag from the `pip-licenses` call. `pip-licenses` 6.0.0
  rejects it unless `--fail-on`, `--allow-only` or `--warn-on` is set, which broke the build.
- License check script: ignore `setuptools` (MIT), which `pip-licenses` 6.0.0 no longer skips as a system package and
  reports with an `UNKNOWN` license.

## [1.14.3] - 2026-11-27

### Changed

- Updated dependencies.

## [1.14.2] - 2026-11-20

### Changed

- Updated dependencies.

## [1.14.1] - 2026-11-13

### Changed

- Updated dependencies.

## [1.14.0] - 2026-11-12

### Added

- Allow `sidebar_position`, `sidebar_after` and `sidebar_before` in page front matter, checking their shape
  only; the new finding `INVALID_FRONT_MATTER_VALUE` reports a wrong one. Needs doc service ≥ 4.5.0.
- Accept and upload `sidebar-position`, `sidebar-after` and `sidebar-before` on HTML documentation sets.

## [1.13.2] - 2026-11-06

### Changed

- Updated dependencies.

## [1.13.1] - 2026-10-30

### Changed

- Updated dependencies.

## [1.13.0] - 2026-10-16

### Added

- Support CloudWatch failure diagnostics for FireLens (`awsfirelens` / `cloudwatch_logs`)
  alongside `awslogs`, including mixed tasks and direct stream links.
- Add `has_cloudwatch_configuration` to container diagnostics to identify supported CloudWatch
  outputs while preserving the existing `has_awslogs_configuration` flag for the `awslogs` driver.

## [1.12.3] - 2026-10-13

### Changed

- Updated dependencies.

## [1.12.2] - 2026-10-07

### Fixed

- Never treat a publishable page or browser code (`.mdx`, `.html`, `.js`, `.css`, ...) as a diagram
  source, so an MDX page beside an image is neither pruned nor reported stale when only its text changes.
- Pair every export format of one source, so a stale `flow.svg` is reported even when `flow.png` was updated.

## [1.12.1] - 2026-10-07

### Fixed

- Preserve HTML microsite assets and the positional `SetOutcome` constructor contract.
- Preserve AsciiDoc/PlantUML input dependencies and check referenced exports against original history before writing output.
- Preserve full-tree diagram pair assignments when selecting referenced images with overlapping names.
- Query literal filenames, report Git failures, and resolve linked-worktree shallow paths without requiring Git 2.31.

## [1.12.0] - 2026-10-07

### Added

- Add documentation pipeline helpers for configuration loading, set selection, version
  precedence, literal POM versions and commit timestamps.

## [1.11.0] - 2026-10-02

### Added

- Support for diagrams in documentation sets. A diagram is committed as two files side by side, the editable
  source (`images/overview.drawio`) and the image exported from it by hand (`images/overview.svg`). The new
  `check_diagram_sources` reports `STALE_DIAGRAM_IMAGE` when a source was committed after its image, so a
  forgotten export fails the validation instead of leaving the published page showing an older picture, and
  `UNDATABLE_DIAGRAM_HISTORY` when the checkout cannot date the diagrams at all. `diagram_pairs_of` and
  `diagram_sources_of` expose the pairing rule.
- `validate_documentation_sets` takes `deepen_diagram_history`, which lets the diagram check fetch the history
  a shallow checkout lacks. Only a set that actually has a diagram ever causes a fetch.

### Changed

- `collect_documentation_paths` leaves the diagram sources out: a `.drawio` is not an extension the doc service
  publishes, so a set carrying one would be refused. Pass `keep_diagram_sources=True` for the unfiltered list.
- `SetOutcome` carries a third report, `diagrams`, and `Finding.location` a third value, `diagrams`.

## [1.10.1] - 2026-09-17

### Fixed

- Support AsciiDoc preparation for build-generated documentation as well as standalone documentation.
  Detect the configuration layout from `docs` or `generated-docs` without an additional mode parameter.
  Preserve build settings and validate each generated entry's subject before conversion and upload.

## [1.10.0] - 2026-09-17

### Added

- Convert AsciiDoc documentation, including Spring Modulith canvases and PlantUML diagrams, to
  Markdown before validation and upload. Conversion tools are provisioned by the caller.
- Prepare documentation configuration without changing the upload contract; reject entries that
  would replace the same Markdown set after conversion.

## [1.9.0] - 2026-09-15

### Added

- **The documentation a build generates can be read from a pipeline configuration of its own.**
  `documentation_sets_from_entries` takes a list in which every entry names its own subject - one
  build can generate the documentation of a component and of a library beside it - and refuses what
  a build may not state: a `version`, which the pipeline knows from what it built, a `site` and the
  branches that publish. A caller says which source formats it uploads, so a pipeline that publishes
  a folder without looking at its content is not handed Markdown; two entries that would publish
  over one another are refused naming both.
- `upload_query_parameters` and `upload_documentation_sets` take a `version_source`, the sentence
  that says where a missing version should come from - the input of a build step rather than the
  documentation configuration.

### Changed

- **An upload id is derived from the identity of a documentation set**, not from its folder alone:
  its type, subject, source format, location, topic and path. One run can upload one folder as two
  sets, and two workflows of one run share the run and the attempt, so two uploads would otherwise
  have been taken for a retry of one another. A retry of one upload still repeats its id.

## [1.8.0] - 2026-09-11

### Added

- **Which branches publish the documentation of a repository is configurable.** `publish-branches`
  at the root of the documentation configuration holds one list of branch patterns for the whole
  repository; `publish_branches_of` reads it and `publishes_from` decides, saying which rule decided
  and why in a sentence a pipeline prints. Without the key a repository publishes from its default
  branch and nothing else; with it, from the branches the patterns match and nothing else - stating
  patterns replaces the default rule rather than adding to it, and an empty list is refused. The
  patterns are branch globs where `*` stops at a `/`, so `release/*` does not match `release/1.2/hotfix` and
  `feature/**` does match `feature/a/b`. A tag publishes nothing. See
  [Documentation upload](docs/doc-upload.md#which-branches-publish).

### Changed

- Updated dependencies.

## [1.7.0] - 2026-09-11

### Added

- Documentation upload for the jEAP doc workflow: `upload_documentation_sets` packs every
  documentation set it is given into a ZIP of exactly the files it validated and uploads it to the
  jEAP doc service, which takes it over into the documentation it generates. The upload id of a set
  is derived from the identity of the run, so a retry repeats an upload while a re-run starts a new
  one, and the same file is sent on every attempt. A set the doc service would not publish is
  reported with its findings, in the layout the validation prints them in, rather than as a failed
  request. See [Documentation upload](docs/doc-upload.md).
- `DocumentationSet.upload_query_parameters` selects what an upload says about itself - what the
  structure validation sends, plus the version of the component or library and the provenance of the
  commit. A set that needs a version and has none is refused before the doc service sees it.

### Changed

- The message of a `413` from the doc service says that a documentation set holds more files than a
  set may, which is what the limit bounds - it is no longer only about a `path` pointing at more than
  the documentation.
- `DocServiceRequestError` carries a `report`: the findings of the one refusal that is about the
  documentation rather than about the request, and `None` for every other. A caller can branch on it
  without asking which endpoint answered.
- `doc_path_tree.documentation_set_root` turns the `path` of a documentation configuration entry
  into the folder to walk, which the validation and the upload both do.

## [1.6.0] - 2026-09-09

### Added

- Documentation validation for the jEAP doc workflow: `validate_documentation_sets` validates every
  documentation set a repository configures - the content of its Markdown in the pipeline, the path
  tree against the structure template in the jEAP doc service - and renders the report a workflow
  prints. `documentation_sets_from_config` reads the configuration: what the repository documents at
  its root, its documentation sets under `docs`. See
  [Documentation validation](docs/doc-validation.md).
- `oauth_token.fetch_client_credentials_token` obtains an access token with the OAuth 2.0 client
  credentials grant, retrying an authorization server that answers with a server error or cannot be
  reached. It knows nothing about the service being called, so any pipeline calling a jEAP service
  with a client of its own can use it.

### Changed

- New runtime dependencies `markdown-it-py` and `PyYAML`, both MIT, for the CommonMark parse and
  the front matter of a documentation page.
- **The minimum Python version is now declared as 3.10**, up from 3.8. It has been the effective
  minimum for a while: the pinned `boto3` and `requests` both require 3.10 or newer, so an install
  on 3.8 or 3.9 already failed to resolve. `markdown-it-py` requires it too.

## [1.5.2] - 2026-09-04

### Changed

- Updated dependencies.

## [1.5.1] - 2026-08-28

### Changed

- Updated dependencies.

## [1.5.0] - 2026-08-26

### Changed

- Updated dependencies.

## [1.4.0] - 2026-08-21

### Changed

- Updated dependencies.

## [1.3.0] - 2026-08-20

### Added

- Added an explicit `get_failure_diagnostics` ECS API returning structured service, stopped-task,
  container and optional CloudWatch log diagnostics without writing application logs to output.
- ECS failure diagnostics now include a direct CloudWatch console URL for each container with a
  complete `awslogs` configuration.

### Changed

- ECS deployment image tags are now compared exactly.
- The deployment waiter now stops immediately and raises `DeploymentFailedError` when ECS reports
  a failed rollout.
- `DeploymentFailedError` retains the failed task definition for each service. Callers can pass this
  information to `get_failure_diagnostics` to retrieve diagnostics for the failed deployment even
  if ECS has already rolled back to the previous task definition.

### Fixed

- Catch AWS client failures through `botocore.exceptions.ClientError`, avoiding secondary exception
  lookup errors while polling ECS.
- Runtime-injected ECS containers without an `awslogs` task-definition entry no longer produce
  misleading CloudWatch location or log retrieval errors.

## [1.2.0] - 2026-08-14

### Changed

- Updated dependencies.

## [1.1.0] - 2026-07-31

### Changed

- Updated dependencies.

## [1.0.0] - 2026-07-24

### Removed

- **BREAKING:** Removed `wait_until_new_deployment_has_occurred`. Use `wait_until_deployments_completed`
  instead, which polls all services in a single loop, correctly reports "waiting for rollout" instead of
  the previous deployment's stale `rollout COMPLETED`, and returns a mapping of service name to deployed
  task definition ARN rather than a single ARN.

## [0.20.1] - 2026-07-24

### Fixed

- Dependabot auto version bump workflow now also triggers when Dependabot updates an already-open PR
  (e.g. a superseding push), not just on PR open, so those updates no longer merge without a version
  bump and changelog entry.

## [0.20.0] - 2026-07-24

### Added

- New multi-service ECS deployment wait function `wait_until_deployments_completed` polling all services
  in a single loop with concise progress logging: one aligned line per service state change (waiting for
  rollout -> rollout started -> rollout in progress -> rollout completed) prefixed with the elapsed time,
  a single-line heartbeat while nothing changes, and a timeout error listing the incomplete services with
  their last known state.
- New `get_deployment_status` function and `DeploymentStatus` model deriving an explicit deployment state
  by comparing the PRIMARY deployment's image against the expected version first: while the previous
  image is still deployed the state is "waiting for rollout" instead of misleadingly reporting the old
  deployment's rollout state as COMPLETED.

## [0.19.0] - 2026-07-17

### Changed

- Updated dependencies.

## [0.18.1] - 2026-07-16

### Fixed

- Flush progress and status output of the ECS deployment and undeployment checkers immediately, so it
  appears in real time in CI logs (stdout is block-buffered when not attached to a terminal, which
  delayed all progress lines until process exit).

## [0.18.0] - 2026-07-16

### Added

- The ECS deployment checker periodically logs (every 30 seconds by default, configurable via the new
  `progress_interval` parameter) the current vs the expected deployment state while waiting: service name,
  rollout state, running/pending/failed task counts, and the currently deployed image vs the expected
  image version. The completion message now includes the service name as well.

## [0.17.0] - 2026-07-15

### Changed

- Updated dependencies.

## [0.16.0] - 2026-07-15

### Changed

- Updated GHA workflow dependencies, move to trusted publishing on PyPI

## [0.15.2] - 2026-03-27

### Changed

- twine updated to version 6.2.0
- build updated to version 1.4.2
- boto3 updated to version  1.42.77
- requests updated to version 2.33.0

## [0.15.1] - 2026-03-26

### Changed

- boto3 updated to version 1.42.75
- requests updated to version 2.32.5
- pip-licenses updated to version 5.5.1
- pytest updated to version 9.0.2

## [0.15.0] - 2026-03-18

### Changed

- Both Docker coordinates and artifact URL are required for the deployment log service, as they serve distinct purposes and are both included in the deployment log request DTO.

## [0.14.5] - 2026-01-29

### Changed

- Accept all 2xx response codes as success in test_orchestrator module.

## [0.14.4] - 2025-10-27

### Changed

- Added dependencies to pyproject.toml.

## [0.14.3] - 2025-10-16

### Fixed

- Third party license markdown file is no longer empty

## [0.14.2] - 2025-10-16

### Fixed

- Third party license file generation now includes all dependencies again

## [0.14.1] - 2025-10-16

### Fixed

- Correct timezone handling in deployment_log_operations.py

## [0.14.0] - 2025-10-08

### Changed

- record_undeployment in pact_operations module does not throw an exception if the pacticipant is already undeployed.

## [0.13.0] - 2025-09-18

### Changed

- Removed OpenAPI upload operations

## [0.12.0] - 2025-08-13

### Added

- Added ecs_undeployment_checker module.
- Added pact undeployment in pact_operations module.
- Added delete deployments in message_contract_service_operations module.
- Added Undeployment model and undeploy method in deployment_log_operations module.

## [0.11.0] - 2025-07-29

### Changed

- Remove system name API path fragment when posting OpenAPI specs to the archrepo service
- Remove system name parameter in post_openapi_spec_to_archrepo_service
- Pinned requirements to specific versions

## [0.10.0] - 2025-06-26

### Added

- Set deployment_types = {"CODE"} in deploymentlog request dto

## [0.9.0] - 2025-06-17

### Added

- Added `test_orchestrator` module.

## [0.8.0] - 2025-05-22

### Added

- Added `remedy_operations` module.

## [0.7.0] - 2025-05-08

### Added

- Added `archrepo_operations` module.

## [0.6.0] - 2025-05-07

### Added

- Added readyForDeploy check in `deployment_log_operations`

## [0.4.0] - 2025-03-14

### Added

- Added `deployment_log_model` module.
- Added `deployment_log_operations` module.

## [0.3.4] - 2025-02-20

### Changed

- The parameter `services` is passed for the `send_repository_dispatch_event` function as List[str] instead of a comma seperated list.

## [0.3.3] - 2025-02-19

### Changed

- Removed interval configuration from PACT record-deployment

### Added

- Automated staging module

## [0.3.2] - 2025-02-19

### Changed

- Used typification in current modules.

## [0.3.1] - 2025-02-19

### Fixed

- Use '--environment' instead of '--to-environment' for PACT record-deployment

## [0.3.0] - 2025-02-13

### Added

- Added PACT modules. 

## [0.2.0] - 2025-01-31

### Added

- Added module ecs_deployment_checker and github_dispatch_event.

## [0.1.3] - 2025-01-28

### Added

- Added automated license check and filled requirements.txt.

## [0.1.2] - 2025-01-28

### Changed

- Changed License name to SPDX standard.

## [0.1.1] - 2025-01-28

### Changed

- Changed from MIT License to Apache License 2.0.

### Added

- Added THIRD-PARTY-LICENSES.md and generation in the pipeline. 

## [0.1.0] - 2025-01-27

### Added

- Initial version with Hello jEAP example
