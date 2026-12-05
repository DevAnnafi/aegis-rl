# Gate P: PrimAITE Installation and Execution

## 1. Session information

- Date: 2026-12-03
- Start time: 19:48 EST (reconstructed)
- End time: 2026-12-04 20:36 EST (seeded episode run)
- Total elapsed working time: 114 of 120 minutes (43 on 2026-12-03 + 71 on 2026-12-04, 19:25–20:36)
- Deadline: 21:48 EST
- Time limit: 120 minutes
- Environment: WSL2 Ubuntu
- Python version: 3.11.18
- Installation scope: Base PrimAITE package only
- Target release: v4.0.0
- Repository commit hash: 98617981d7f6ae2c3ffd9a8cc39944e05c9a09ea

### Start time reconstruction

The evaluation start time was not recorded when
the clock initially started.

On 2026-12-03 at 20:20:39 EST, filesystem timestamps
were inspected to reconstruct a conservative start time.

Observed timestamps:

- Parent workspace directory: 19:48:18 EST
- PrimAITE repository checkout files: 19:58:36 EST
- Initial virtual environment inside clone: 20:01:51 EST
- Corrected virtual environment files: 20:03:37 EST
- Initial dependency snapshot: 20:05:29 EST

The earliest observed timestamp was selected and
rounded down to 19:48 EST.

Filesystem modification timestamps do not establish
the exact evaluation start time. The selected time
is a conservative reconstruction rather than a
directly recorded start.

The resulting deadline is 21:48 EST.

At approximately 20:20 EST:

- Elapsed time: 32 minutes
- Remaining time: 88 minutes

The evaluation clock was not restarted or extended.

## 2. Acceptance rule

Maximum duration: 120 minutes.

The installation phase passes only if:

1. PrimAITE installs successfully in an isolated environment.
2. At least one seeded episode completes successfully.
3. No simulator source files are modified.
4. No more than two dependency or build-tool pin changes are used.
5. All conditions are satisfied within 120 minutes.

Failure to satisfy these conditions terminates the fallback
evaluation.

### Build-tool decision

Changes to build-tool versions, including pip, setuptools
and wheel, count toward the two-change limit if they are
required to resolve installation failures.

All changes must be documented. Simulator source edits
are prohibited.

The two-change limit applies cumulatively across both
the installation and functional evaluation phases.

Only the base PrimAITE package will be installed.
The optional rl extra will not be installed.

## 3. Step 0: Pre-evaluation decisions

### Question 1: Which version should be tested and why?

I propose testing the v4.0.0 release tag rather than
the dev branch.

A tagged release provides a fixed version that can be
identified and reproduced in subsequent experiments.

According to the preceding literature review, v4.0.0
was released on March 18, 2025.

Python 3.11 will be used because it falls within
PrimAITE's declared Python compatibility range and
is explicitly listed among its supported Python
version classifiers.

The release tag, commit hash and dependency declarations
will be verified before installation.

The selected release will not be changed during
feasibility testing without technical review.

### Question 2: What counts as a completed episode?

A completed episode must satisfy the following:

1. A valid PrimAITE scenario configuration is loaded.
2. A defensive-agent Gymnasium environment is initialized.
3. The environment is reset using an explicit seed.
4. Valid defensive actions are submitted through step().
5. Observations, rewards, termination and truncation
   values are returned successfully.
6. Execution continues until terminated or truncated
   becomes True.
7. The episode finishes without an unhandled exception.
8. The episode output is saved as supporting evidence.

A trained reinforcement learning policy is not required
for this installation-phase evaluation.

A valid deterministic defensive action-selection
strategy is sufficient.

A manually interrupted episode does not count as a
completed episode.

One completed seeded episode establishes basic execution
feasibility, not deterministic reproducibility.

Reproducibility will be investigated separately during
the functional evaluation phase.

## 4. Timed activity log

| Task | Minutes | Problem | Fix |
|---|---:|---|---|
| Clone PrimAITE | 2 | None | None required |
| Check out v4.0.0 | 2 | None | None required |
| Create Python 3.11 environment | 2 | Virtual environment created inside cloned repository | Correction pending approval |
| Verify release and environment | 2 | Incorrect virtual environment location | Identified during verification |
| Read PrimAITE README | 2 | None | Identified base installation and setup instructions |
| Initial installation attempt | 2 | Distribution not found at PrimAITE/PrimAITE | Incorrect working directory identified; correction pending approval |
| Correct workspace and virtual environment | | Previous environment located inside clone | Created isolated environment in gate-p/.venv |
| Install PrimAITE base package | 1 | Nonfatal warning: typer==0.29.3 does not have an extra named all | Successfully installed 130 packages without dependency changes |
| Verify PlatformDirs destinations | 2 | None | Identified application data, configuration and log paths |
| Execute primaite setup | 3 | ModuleNotFoundError: No module named 'pkg_resources' | Proposed setuptools installation; pending reviewer approval |
| Dependency change 1/2 | 2 | Undeclared runtime dependency: ModuleNotFoundError: pkg_resources in primaite/__init__.py | setuptools: not installed → 75.6.0 (PrimAITE's own dev pin); approved by technical reviewer |
| Reconstruct evaluation start time | 2 | Start time was not recorded initially | Inspected filesystem timestamps; conservatively established 19:48 EST start and 21:48 EST deadline |
| Dependency change 2/2 | 2 | Missing Click dependency with Typer 0.29.3 | Applied approved Typer 0.15.4 pin |
| Retry post-installation setup | 2 | None preventing completion | PrimAITE setup completed successfully at 20:23:17 EST |
| Verify resolved dependencies | 1 | None | Confirmed Typer 0.15.4 and Click 8.1.8 |
| Verify setup side effects | 1 | None | Confirmed generated user directories, example configurations and application files |
| Save dependency snapshot | 1 | None | Saved pip-freeze.txt containing 132 lines |
| Verify source integrity | 1 | None | Git status and diff returned empty output |
| Discover example configurations and tests | 1 | None | Located scenario configurations and PrimaiteGymEnv usage |
| Inspect episode configuration and environment API | 1 | Potential KeyError in set_random_seed when torch is unavailable | Identified suitable defensive scenario, fixed action and explicit seeding interface; runtime verification pending |
| Write suspension record and seeding decision (2026-12-03) | 3 | None | Suspended at 20:28; note saved 20:31; counted as working time |
| Resume; select config copy (2026-12-04) | ~5 | Three copies of data_manipulation.yaml; tests copy differs | Used src/primaite/config/_package_data copy (hash prefix 73c93965) |
| Write run_episode.py | ~60 | Signature copied as a def by mistake; corrected | Final script saved 20:31 |
| Pause at 19:54 cancelled | — | run_episode.py edited during the pause (saved 20:31) | Pause voided; all time since 19:25 counted; deadline stayed 20:42 |
| First run attempt | ~2 | VS Code Run button used Windows Python: ModuleNotFoundError: yaml | Reran in WSL with .venv/bin/python; no dependency change used |
| Second run attempt | ~1 | Leading `!` in the WSL shell negated `cd`, so the script did not run | Reran without `!`; no dependency change used |
| Seeded episode run | ~1 | KeyError: 'torch' in set_random_seed() during env.reset(seed=42) | None permitted under §7.4; installation phase fails |
| Final integrity check | 1 | None | status --porcelain and diff --stat empty; HEAD 98617981 |
| **Total (working time, both days)** | **114** | | Row minutes after resumption are approximate; total is from recorded times |

## 5. Installation results

- PrimAITE version: 4.0.0
- Commit hash: 98617981d7f6ae2c3ffd9a8cc39944e05c9a09ea
- Release tag: v4.0.0
- Base package installation successful: Yes
- Packages installed during initial installation: 130
- Dependency changes during initial installation: 0/2
- Gymnasium version: 0.28.1
- NetworkX version: 3.1
- NumPy version: 1.26.4
- RL extras installed: No
- Developer extras installed: No
- Post-installation setup: Succeeded after dependency changes 1 and 2 (see §5.9)
- Seeded episode completed: No; `env.reset(seed=42)` raised KeyError: 'torch' (see §8)
- Final simulator source integrity: Clean (see §8.3)

### 5.1 Initial installation warning

The package `typer==0.29.3` does not have an extra
named `all`.

The warning did not prevent successful installation.
No dependency changes were introduced to address
this warning.

### 5.2 Post-installation setup failure

Command:

`.venv/bin/primaite setup`

Error:

`ModuleNotFoundError: No module named 'pkg_resources'`

The base package installed successfully, but PrimAITE
failed during runtime initialization because
`pkg_resources` was unavailable.

At the time of failure, no dependency changes had
been applied.

#### Root cause

PrimAITE v4.0.0 imports `pkg_resources` during runtime
initialization but does not declare setuptools as a
runtime dependency.

Standard Python 3.11 virtual environments created using
`python -m venv` normally include setuptools. Virtual
environments created using `uv` do not include
setuptools by default.

This exposes an undeclared runtime dependency.

### 5.3 Dependency change 1

- Package: setuptools
- Previous version: Not installed
- Approved version: 75.6.0
- Version selection basis: PrimAITE's own development dependency pin
- Reviewer approval: Approved
- Implementation status: Pending verification
- Dependency change allocation: 1/2
- Simulator source modifications: None introduced to address this failure

Approved installation command:

`uv pip install --python .venv/bin/python "setuptools==75.6.0"`

The selected version follows PrimAITE's own dependency
declarations rather than introducing an independently
selected version.

### 5.4 Implications for Python 3.12 compatibility

Python 3.12 removed setuptools from the default
packages installed by `venv`.

Consequently, a clean Python 3.12 environment without
setuptools would be expected to encounter the same
missing runtime dependency.

This finding is relevant to the Python 3.12
compatibility assessment in Section 14.4 of the
OQ-001 decision document.

Python 3.12 execution compatibility remains
experimentally unverified.

### 5.5 Post-installation setup destinations

Source inspection and PlatformDirs verification
identified the following destinations:

- User home: `~/primaite/4.0.0`
- User sessions: `~/primaite/4.0.0/sessions`
- User configurations: `~/primaite/4.0.0/config`
- User notebooks: `~/primaite/4.0.0/notebooks`
- Application data: `~/.local/share/primaite/4.0.0`
- Application configuration: `~/.config/primaite/4.0.0`
- Application logs: `~/.local/state/primaite/4.0.0/log`

These destinations are outside the cloned simulator
repository and the Gate P workspace.

The setup function can overwrite example configurations
and demo notebooks.

The user home directory did not exist before the
initial setup attempt.

Actual file creation remains pending verification
following successful setup.

### 5.6 Current installation-phase status

- Base package installation: Passed
- Runtime initialization: Failed on initial attempt
- Dependency correction: Approved
- Dependency changes applied: 0/2
- Dependency changes approved: 1/2
- Post-installation setup: Pending successful retry
- Seeded episode execution: Pending
- Final source integrity verification: Pending
- Gate P installation-phase verdict: Pending at this checkpoint; final verdict Fail (see §9)

### 5.7 Post-installation setup retry

The approved setuptools installation was verified
successfully.

- Installed setuptools version: 75.6.0
- pkg_resources import: Successful
- Deprecation warning: Nonfatal
- Dependency changes applied: 1/2

The setup command was executed again:

`.venv/bin/primaite setup`

The previous pkg_resources error no longer occurred.

However, execution failed with a new error:

`ModuleNotFoundError: No module named 'click'`

The error originated in
`primaite/utils/cli/dev_cli.py`, line 2.

#### Dependency declaration inspection

PrimAITE declares the following runtime dependency
in pyproject.toml, line 37:

`typer[all]>=0.9`

The declaration does not specify an upper version bound.

Click is not explicitly declared as a dependency
in the inspected pyproject.toml.

The dev_cli.py module directly imports click and
uses click.Choice within typer.Option declarations.

The initial installation resolved Typer 0.29.3,
which produced a warning that the all extra
does not exist.

These findings suggest a potential dependency
compatibility issue involving newer Typer releases.

The exact relationship between the installed Typer
version and the missing Click dependency requires
further investigation.

#### Correction status

- Dependency changes consumed: 1/2
- Dependency changes remaining: 1/2
- Second dependency change: Not applied
- Technical reviewer approval: Pending
- Post-installation setup: Blocked

### 5.9 Successful post-installation setup

Following the second approved dependency correction,
the PrimAITE setup command completed successfully.

Command:

`.venv/bin/primaite setup`

Completion output:

`2026-12-03 20:23:17,122: PrimAITE setup complete!`

- Setup result: Successful
- Completion time: 20:23:17 EST
- Approximate elapsed evaluation time: 35 minutes
- Approximate remaining evaluation time: 85 minutes
- Dependency changes consumed: 2/2
- Dependency changes remaining: 0/2
- Resolved dependency versions: Pending verification
- Generated files and directories: Pending verification
- Seeded episode execution: Pending
- Gate P installation-phase verdict: Pending at this checkpoint; final verdict Fail (see §9)

No additional dependency corrections or simulator
source modifications are permitted.

### 5.10 Final dependency and setup verification

The following dependency versions were verified
after successful post-installation setup:

- setuptools: 75.6.0
- typer: 0.15.4
- click: 8.1.8

The resolved Click version satisfies Typer 0.15.4's
declared dependency constraint.

Both approved dependency corrections have been
implemented successfully.

- Dependency changes consumed: 2/2
- Dependency changes remaining: 0/2

#### Verified setup side effects

The following directories were observed:

- `~/primaite/4.0.0`
- `~/primaite/4.0.0/config`
- `~/primaite/4.0.0/config/example_config`
- `~/primaite/4.0.0/notebooks`
- `~/primaite/4.0.0/notebooks/example_notebooks`
- `~/primaite/4.0.0/sessions`

The following application files were observed:

- `~/.config/primaite/4.0.0/primaite_config.yaml`
- `~/.local/state/primaite/4.0.0/log/primaite.log`

These are environment side effects outside the
simulator repository and Gate P workspace.

#### Dependency snapshot

The updated dependency snapshot was saved to
`pip-freeze.txt`.

The snapshot contains 132 lines.

#### Source integrity

The following commands returned empty output:

- `git -C PrimAITE status --porcelain`
- `git -C PrimAITE diff --stat`

No tracked simulator source modifications were
detected at this checkpoint.

Final source integrity will be verified again
after episode execution.

## 6. Seeded episode execution

### 6.1 Scenario selection

- Configuration: data_manipulation.yaml
- Configuration source: PrimAITE v4.0.0 example configuration
- Environment: PrimaiteGymEnv
- Controlled agent: defender
- Agent team: BLUE
- Agent type: proxy-agent
- Network nodes: 10
- Network links: 10
- Maximum episode length: 128
- Defensive action count: 78
- Fixed action index: 0
- Fixed action name: do-nothing
- Observation format: Flattened
- Action masking: Enabled
- Evaluation seed: 42

The selected configuration contains a defensive
proxy agent, a red attacker and probabilistic
green agents.

The fixed defensive action is explicitly defined
in the scenario's action map.

The episode runner will continue until the
environment returns terminated=True or
truncated=True.

No external step cap will be imposed.

### 6.2 Environment API inspection

The environment implementation supports:

- PrimaiteGymEnv(env_config=...)
- reset(seed=...)
- step(action)
- action_space
- observation_space
- action_masks()
- close()

The step method returns observation, reward,
terminated, truncated and info.

The inspected implementation sets terminated=False
and calculates truncation through the game object.

### 6.3 Potential seeding defect

Source inspection identified a potential defect
in set_random_seed() within:

src/primaite/session/environment.py

The module catches ModuleNotFoundError when
importing torch, but subsequently accesses:

sys.modules["torch"]

If torch is unavailable and the corresponding
module entry is absent, this access may raise
KeyError.

The base PrimAITE installation does not include
the optional RL dependencies.

The potential defect has not yet been confirmed
through execution.

No additional dependencies, simulator source
modifications or runtime workarounds will be
introduced.

Dependency changes consumed: 2/2.

## 7. Evaluation suspension

### 7.1 Suspension record

| Field | Value |
|---|---|
| Date | 2026-12-03 |
| Reconstructed start time | 19:48 EST |
| Suspended at | 20:28 EST |
| Elapsed at suspension | 40 minutes |
| Remaining working time | 80 minutes |
| Dependency changes used | 2/2 |
| Dependency changes remaining | 0/2 |
| Resumed at | 2026-12-04 19:25 EST |
| Revised deadline | 2026-12-04 20:42 EST (19:25 + 77 min) |
| Reviewer approval | Approved |
| Second suspension | 2026-12-04 19:54 EST; cancelled because run_episode.py was edited during it |
| Installation-phase verdict | Fail (see §9) |

### 7.2 State at suspension

- PrimAITE v4.0.0 installed successfully.
- Post-installation setup completed successfully.
- Both permitted dependency changes consumed.
- Final dependency snapshot saved.
- Git working tree verified clean at the last checkpoint.
- No tracked simulator source modifications detected.
- Defensive scenario selected.
- Fixed do-nothing action index identified.
- Environment API inspected.
- Potential seeding defect identified through source inspection.
- run_episode.py created but remains empty.
- Seeded episode execution not attempted.
- Functional evaluation not started.

### 7.3 Time budget clarification

2026-12-03: Technical reviewer approved suspension
of the installation-phase evaluation.

Suspension clarifies that the 120-minute limit
counts working time. No pass condition, change
limit or time budget is relaxed.

Previously recorded elapsed times of 32 and 35
minutes represent intermediate evaluation
checkpoints rather than the final elapsed time
at suspension.

The evaluation clock will resume with only the
unused portion of the original working-time budget.

No PrimAITE implementation, source inspection,
dependency investigation, documentation research
or episode runner development will occur during
the suspension.

### 7.4 Pre-execution seeding decision

The following decisions were established before
attempting seeded episode execution.

#### Installing PyTorch

Installing PyTorch is prohibited because both
permitted dependency changes have been consumed.

If successful seeded execution requires installing
PyTorch, the installation phase fails.

#### Runtime workarounds

Modifying sys.modules, injecting substitute modules,
monkey-patching set_random_seed(), or otherwise
altering simulator behavior through the episode
runner is prohibited.

Although these approaches may leave tracked
simulator source files unchanged, they would bypass
the simulator behavior being evaluated.

#### Configuration-only seeding

Configuration-only seeding is insufficient to
satisfy the previously established requirement
to reset the environment using an explicit seed.

The episode runner must invoke:

env.reset(seed=42)

#### Failure interpretation

If explicit seeded reset fails and successful
execution requires a prohibited correction,
the installation phase fails.

The potential seeding defect remains unverified
until the episode runner is executed.

No failure verdict is assigned solely on the
basis of static source inspection.

### 7.5 Resumption conditions

Before resuming any PrimAITE work:

- Record the actual resumption date and time.
- Confirm the remaining working-time budget.
- Calculate the revised deadline.
- Resume the evaluation clock.
- Continue with the episode runner assignment.

All previously established acceptance conditions
and stopping rules remain in effect.

### Step 0 status

- [x] Proposed simulator version identified.
- [x] Version selection rationale documented.
- [x] Completed episode defined.
- [x] Build-tool decision documented.
- [x] Acceptance rule recorded.
- [x] Technical reviewer approval received.
- [x] Evaluation clock started.

### Technical reviewer approval

- Approval date: 2026-12-03
- Selected release: v4.0.0
- Expected commit prefix: 98617981
- Release date: 2025-03-18
- dev branch commit prefix: b48ed25b
- dev is three commits behind v4.0.0, with no file differences.

The technical reviewer verified that v4.0.0 contains
the same code examined during the earlier static
source inspection in §8.4 and P2-Q4.

Verified dependency declarations:

- Python: >=3.9, <3.13
- NetworkX: ==3.1
- Gymnasium: ==0.28.1
- NumPy: ~=1.23

The release commit hash will be independently verified
after cloning.

### Episode execution clarification

No external step cap will be imposed. The episode must
continue until the environment reports termination
or truncation, subject to the overall evaluation deadline.

The intended fixed defensive action is do-nothing,
subject to verification that the selected configuration
supports this action.

The exact action identifier will be recorded before
episode execution.

### Approval status

- [x] Technical reviewer approval received.
- [x] Version selection approved.
- [x] Episode definition approved.
- [x] Build-tool decision approved.

## 8. Seeded episode result

### 8.1 Execution

- Command (from gate-p/): `.venv/bin/python run_episode.py > episode-output.txt 2>&1`
- Run time: 2026-12-04 20:36:38 EST, inside the 20:42 deadline
- Configuration: PrimAITE/src/primaite/config/_package_data/data_manipulation.yaml (hash prefix 73c93965)
- Seeding: `env.reset(seed=42)` only, as required by §7.4
- Fixed action: index 0 (do-nothing)

### 8.2 Outcome

`env.reset(seed=42)` raised an exception before the first step:

```
File ".../primaite/session/environment.py", line 172, in reset
    set_random_seed(seed, self.generate_seed_value)
File ".../primaite/session/environment.py", line 58, in set_random_seed
    if sys.modules["torch"]:
KeyError: 'torch'
```

The full output is saved in `episode-output.txt`.

`set_random_seed()` indexes `sys.modules["torch"]` directly. When PyTorch has not been imported, the key is absent and Python raises KeyError. Any explicitly seeded reset therefore fails in a base install without PyTorch.

This confirms the defect identified by static inspection in §6.3 and in P2-Q4 of the OQ-001 note.

### 8.3 Source integrity

Run after the episode attempt:

- `git -C PrimAITE status --porcelain`: empty
- `git -C PrimAITE diff --stat`: empty
- `git -C PrimAITE rev-parse HEAD`: 98617981d7f6ae2c3ffd9a8cc39944e05c9a09ea

No simulator source files were modified. The untracked `PrimAITE/build/` folder is an ignored installation artifact.

## 9. Final result

- Result: **Fail (installation phase)**
- Reason: the explicitly seeded reset required by §14.2 raised `KeyError: 'torch'` in PrimAITE's own `set_random_seed()`. Every available fix was ruled out in advance by §7.4: installing PyTorch would be a third dependency change, runtime patching is prohibited, and configuration-only seeding does not meet the explicit-seed requirement.
- Working time used: 114 of 120 minutes
- Dependency changes used: 2/2 (setuptools 75.6.0; typer 0.15.4)
- Acceptance rule: preserved without modification
- Functional evaluation phase: not conducted
- Next action: proceed with Custom under §14.5 of the OQ-001 note

### 9.1 Interpretation

This result shows that PrimAITE v4.0.0, installed as the base package without PyTorch, cannot complete an explicitly seeded reset.

It does not show whether PrimAITE works with the `rl` extra installed, and it says nothing about the quality of its simulation, its observation model or its suitability for Aegis beyond this defect.

The defect was identified by static inspection before execution and confirmed at runtime.
