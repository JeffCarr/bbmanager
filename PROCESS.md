# PROCESS.md — Project Collaboration Process, Workflow, and Standards

This document defines the complete workflow for collaborating on the
Godot 4 + GDScript project located at:
git@github.com:JeffCarr/bbmanager.git

It applies to:
- Human developers
- AI assistants (Codex, GPT, Gemini, Claude, etc.)
- Any IDE or environment used in development


=====================================================================
# 1. Project Documents and Their Purpose
=====================================================================

## CHANGELOG.md
Tracks all feature additions, fixes, refactors, and updates.

Format:
~~~
## [YYYY-MM-DD] <feature-or-fix-name>
- Summary
- Files modified
- Reason/intent
~~~

Every Pull Request MUST include at least one CHANGELOG entry.


## CHATLOG.md
Chronological log of design decisions and AI/human collaboration updates.

Format:
~~~
### YYYY-MM-DD HH:MM
- Summary of discussion, decision, or AI reasoning
- Optional: links to PRs or issues
~~~

Every Pull Request MUST add at least one CHATLOG entry summarizing what changed and why.


## PROCESS.md
This file — the canonical source of:
- Git workflow rules
- PR rules
- Branching strategy
- GDScript standards
- Scene/script structure guidelines
- AI interaction rules

Any change to the development process must be reflected here.


## KNOWN_ISSUES.md
Active bugs, missing features, limitations, and technical debt.

Format:
~~~
## <Issue Title>
- Description
- Steps to reproduce
- Affected files
- Suggested fix
- Workaround (optional)
- Assigned to (Human or AI)
- Status: Open | In Progress | Resolved
~~~

When an issue is discovered but not fixed in the same work unit, it MUST be added to KNOWN_ISSUES.md.
When an issue is resolved in a PR, the corresponding entry MUST be updated to Status: Resolved and referenced in the PR description.


=====================================================================
# 2. Repository Structure
=====================================================================

Target structure (minimal):

~~~
project-root/
  CHANGELOG.md
  CHATLOG.md
  PROCESS.md
  KNOWN_ISSUES.md
  .editorconfig
  .gitignore
  godot/
    project.godot
    scenes/
    scripts/
    assets/
    tests/
~~~

Subdirectories under `godot/` may be expanded (e.g., `assets/audio`, `assets/textures`, `scenes/ui`, etc.) as needed.


=====================================================================
# 3. Git Workflow Rules
=====================================================================

## 3.1 Branching Model

- `main`  
  Always stable, reviewed, and in a playable state.

- `feature/<short-description>`  
  New gameplay, systems, UI, or content.
  Example: `feature/add_enemy_ai`

- `fix/<bug-name-or-issue-number>`  
  Bug fixes and patches.
  Example: `fix/enemy-pathfinding-stall`

- `refactor/<area>`  
  Internal changes that do not change behavior (ideally).
  Example: `refactor/input-handling`

- `docs/<topic>`  
  Documentation-only changes.
  Example: `docs/update-process-docs`


## 3.2 No Direct Commits to Main

All changes—human or AI—MUST be submitted via Pull Requests (PRs).
No direct commits to `main` are allowed.

Typical human flow:

1. Sync main:
   - `git checkout main`
   - `git pull`
2. Create a branch:
   - `git checkout -b feature/add_enemy_ai`
3. Apply changes.
4. Commit:
   - `git add ...`
   - `git commit -m "Add basic enemy AI"`
5. Push:
   - `git push -u origin feature/add_enemy_ai`
6. Open a PR in the Git hosting UI.


## 3.3 Required PR Contents

Every PR MUST include:

- PR title describing the change.
- Summary of what changed and why.
- List of changed areas or files.
- Reference to any issues in KNOWN_ISSUES.md being resolved (if applicable).
- At least one new entry in CHANGELOG.md.
- At least one new entry in CHATLOG.md.
- Updates to KNOWN_ISSUES.md if:
  - New issues were discovered, or
  - Existing issues were resolved or clarified.

AI assistants MUST generate PR-ready descriptive text.


=====================================================================
# 4. Coding Standards (GDScript)
=====================================================================

## 4.1 Naming Rules

- Classes: `PascalCase`
  - Example: `PlayerController`, `EnemySpawner`
- Functions: `snake_case`
  - Example: `apply_damage()`, `handle_input()`
- Variables: `snake_case`
  - Example: `current_health`, `max_speed`
- Signals: `snake_case`
  - Example: `health_changed`, `enemy_spawned`
- Constants: `ALL_CAPS`
  - Example: `MAX_SPEED`, `GRAVITY`, `PLAYER_LAYER`


## 4.2 Script Structure Order

Within each `.gd` file, use this order:

1. `extends` and `class_name`
2. Signal declarations
3. Constant declarations
4. Exported variables (`@export` in Godot 4)
5. Regular member variables
6. Lifecycle methods (`_ready`, `_process`, `_physics_process`, etc.)
7. Signal callbacks and event handlers
8. Private/helper methods

Example skeleton:

~~~gdscript
extends CharacterBody2D
class_name PlayerController

signal health_changed(new_health: int)

const MAX_SPEED := 200.0

@export var acceleration: float = 600.0

var current_health: int = 100
var _velocity: Vector2 = Vector2.ZERO

func _ready() -> void:
    _initialize()

func _physics_process(delta: float) -> void:
    _handle_movement(delta)

func _on_hitbox_area_entered(area: Area2D) -> void:
    _apply_collision_damage(area)

func _initialize() -> void:
    # Setup on ready
    pass

func _handle_movement(delta: float) -> void:
    # Input and movement logic
    pass

func _apply_collision_damage(area: Area2D) -> void:
    # Damage logic
    pass
~~~


## 4.3 File Rules

- Prefer one class per `.gd` file.
- File names use `snake_case` and should reflect the main class purpose:
  - `player_controller.gd`, `enemy_spawner.gd`, `main_menu.gd`
- Keep files small and single-responsibility where possible.
- When AI modifies a script, it MUST output the full file contents.


## 4.4 Scene Rules

- Use exported variables to connect scenes and resources.
- Prefer signals for decoupled communication instead of tightly coupled node paths.
- When AI modifies or creates a `.tscn` scene, it MUST output the entire file.


=====================================================================
# 5. IDE & Environment Rules
=====================================================================

- Project must remain IDE-agnostic.
- `.vscode/`, `.idea/`, and other IDE-specific folders must not be committed.
- `.editorconfig` controls indentation and whitespace and MUST be respected by all contributors and AIs.
- Development must be reproducible on any system with:
  - Git
  - Godot 4
  - A POSIX-like shell (or equivalent capabilities)


=====================================================================
# 6. AI Collaboration Rules
=====================================================================

These rules apply to any AI assistant (Codex, GPT, Gemini, etc.).

## 6.1 Required AI Behavior

For every request involving code or docs:

1. Restate the request in your own words.
2. Provide a 2–6 step implementation or debugging plan.
3. Implement the change by providing FULL contents of every modified/created file:
   - GDScript files (`.gd`)
   - Scene files (`.tscn`)
   - Docs: `CHANGELOG.md`, `CHATLOG.md`, `KNOWN_ISSUES.md`, `PROCESS.md` (if process changes)
4. Generate PR-ready text including:
   - Title
   - Description
   - List of changed files
   - Reference to relevant KNOWN_ISSUES entries (if any)
5. Never modify unrelated files.
6. Never assume unseen code; request missing context if required.
7. Never rely on hidden or previous state; use only code and documents shown in the current conversation.
8. Assume that a human will execute Git commands and review the PR.


## 6.2 Multi-AI Support

- Multiple AIs may work on this repository.
- All decisions and rationale of AI changes MUST be summarized in CHATLOG.md.
- Each change MUST be self-contained and reproducible using the information in the PR and repo.


## 6.3 Error and Issue Handling

If an AI discovers a bug:

- If it can be fixed within the current change scope:
  - Fix it.
  - Document the fix in CHANGELOG.md and CHATLOG.md.
- If it cannot be fixed immediately:
  - Add an entry to KNOWN_ISSUES.md.
  - Reference that issue in any related PRs.


=====================================================================
# 7. Testing & Validation
=====================================================================

## 7.1 Running the Game (CLI)

From the project root:
~~~
cd godot
godot4 --path . --run "res://scenes/main/main.tscn"
~~~

(Replace `godot4` with the actual Godot executable name on your system.)

## 7.2 Test Procedure Before PR

Before opening a PR, contributors (human or AI) should ensure:

1. The Godot project opens in the editor without errors.
2. The main scene runs without crashes.
3. Any automated tests configured in the project pass.


=====================================================================
# 8. Human-AI Collaboration Summary
=====================================================================

- Humans own the repository and approve PRs.
- AIs generate code, documentation, and PR-ready descriptions.
- Every change is:
  - Documented in CHANGELOG.md and CHATLOG.md
  - Constrained by PROCESS.md
  - Linked to KNOWN_ISSUES.md when relevant

This ensures consistent, auditable collaboration between humans and AIs.
