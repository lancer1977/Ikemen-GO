# Code Health

## 2026-12-13 - Look for Trouble

<!-- generated-by: llm-quality-scan -->

- repo: `lancer1977/Ikemen-GO`
- path: `lancer1977/Ikemen-GO`
- branch: `develop`
- trigger: scheduled
- reviewed_at_utc: 2026-12-13T09:06:03Z
- reviewed_from: `5a3b90886ba40b7aaa001beb4c95318dcc59c778`
- validation_commands:
  - `ruff check --select E9,F63,F7,F811,F821,F823,B,ASYNC,S110,S112,S324,S602,S605`
  - `shellcheck -f json1 -S warning`
  - `cs-static-patterns`
- next_review_at: 2026-12-27T00:00:00Z

### code issues

- active:
  - LQS-015d9a98 | medium | Remove space after = if trying to assign a value (for empty string, use var='' ... ). | `deploy/game-server/deploy-game-stack.sh:4` (`ALIENWARE_LIVE_ROOT`) | ALIENWARE_LIVE_ROOT="${ALIENWARE_LIVE_ROOT:-/home/lancer1977/game_servers}"
  - LQS-fbba777d | medium | Unused variable | `scripts/smoke/ikemen-local-kfm-smoke.sh:435` (`live_seen_ts`) | live_seen_ts appears unused. Verify use (or export if used externally).
  - LQS-07ec6c71 | medium | Unused variable | `scripts/smoke/ikemen-workflow-matrix.sh:425` (`out_display_name`) | out_display_name appears unused. Verify use (or export if used externally).
  - LQS-2d6f475e | medium | Unused variable | `scripts/smoke/ikemen-workflow-matrix.sh:426` (`out_series`) | out_series appears unused. Verify use (or export if used externally).
  - LQS-f1b10da0 | medium | Unused variable | `scripts/smoke/ikemen-workflow-matrix.sh:427` (`out_genre`) | out_genre appears unused. Verify use (or export if used externally).
  - LQS-ca158b4f | medium | Unused variable | `scripts/smoke/ikemen-workflow-matrix.sh:428` (`out_tags_csv`) | out_tags_csv appears unused. Verify use (or export if used externally).
  - LQS-c51cb066 | medium | Unused variable | `scripts/smoke/ikemen-workflow-matrix.sh:429` (`out_notes`) | out_notes appears unused. Verify use (or export if used externally).
  - LQS-9a6c9b63 | medium | Unused variable | `scripts/smoke/stream-box-ikemen-smoke.sh:282` (`result_attempt`) | result_attempt appears unused. Verify use (or export if used externally).
  - LQS-98340d7d | medium | Unused variable | `scripts/stream-box/ikemen-box.sh:6` (`REMOTE_ROOT`) | REMOTE_ROOT appears unused. Verify use (or export if used externally).
  - LQS-6c40f53d | medium | Unassigned variable | `scripts/stream-box/ikemen-box.sh:36` (`workdir_path`) | workdir_path is referenced but not assigned.
  - LQS-0d064c38 | medium | subprocess.run() called without timeout | `scripts/visual/ikemen-control-snapshots.py:95` (`subprocess.run`) | return subprocess.run(cmd, check=check, text=True, stdout=subprocess.PIPE, stderr=subprocess.PIPE)
  - LQS-b796ab90 | medium | Potential directory change failure | `test.sh:5` (`cd "$ROOT"`) | cd "$ROOT"
- false_positives: none
- stale:
  - none
- reopened:
  - none
- status: active

### next

- recommended_next_slice: Fix `LQS-015d9a98` (Remove space after = if trying to assign a value (for empty string, use var='' ... ).) in `deploy/game-server/deploy-game-stack.sh:4`
- owner: repository-owner
- follow_up_owner: repository-owner
- next_revisit_date: 2026-12-27
- next_work_picker_offered: housekeeping
- next_work_picker_choice: pending
