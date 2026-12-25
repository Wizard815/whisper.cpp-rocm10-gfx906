# HANDOFF: whisper.cpp-rocm10-gfx906

State on 2026-12-24.

**Which branch to start from:** `handoff`. Finished work goes from there to `master`, see "Branches and pull requests".

## What this is

Fork of ggml-org/whisper.cpp for gfx906 on ROCm 10. Fork-only code: `--lazy-load`, `--idle-timeout`, `POST /unload`, a correct `GET /health` in `examples/server/server.cpp`, and the max-ilp compiler flag for HIP. Default branch: `master`.

## State

- `master` = `8b33588a9`, synced to upstream `c331e9c` on 2026-12-12. It was 0 commits behind on 2026-12-20. No open pull requests.
- **The GPU path has never been run on gfx906.** The load/unload lifecycle was tested on CPU only.

## Branches and pull requests

The owner's rule, 2026-12-25: **`handoff` is the place to work from. Finished work goes from `handoff` to `master`.**

- **Local models build this project from now on.** Claude joins only when the owner asks.
- **Working:** make a branch from `handoff` for each task. Merge it into `handoff` yourself and push, with no need to wait for
  anyone. Half-done work may sit there, but it must not break the build or the tests. Never force-push `handoff`.
- **Finished** means the whole task is done and its tests pass. Then open a pull request into `master`. **The owner merges it.** Never
  push to `master`, never merge into it yourself, and never go around the review rule.
- **Keep half-done work out of that pull request.** Do not open it from `handoff` itself, because that would bring everything in
  `handoff` along. Make a clean branch and copy over only the finished task's commits:

  ```bash
  git fetch origin
  git log --oneline --no-merges origin/master..origin/handoff   # find the task's commits
  git checkout -b finished/<task> origin/master
  git cherry-pick -x <commit> <commit>                       # oldest first
  git diff --stat origin/master                                 # only this task's files may show
  ```

  Run the tests again on this branch, then push it. If a commit does not apply because it needs other unfinished work, finish
  that work first. To make this easy, name the task in every commit message, and put changes to this file in commits
  of their own.
- **An upstream sync is different:** it is a merge commit, so do not cherry-pick it. Do it on its own branch from `master`, open the
  pull request from there, and merge that same branch into `handoff`.
- **After the owner merges,** bring `handoff` level: `git checkout handoff && git pull && git merge origin/master`, then push.

## Next tasks, in order

1. Build against the ROCm 10 SDK image: `cmake -B build -DGGML_HIP=1 -DAMDGPU_TARGETS=gfx906 && cmake --build build --target whisper-server whisper-cli whisper-bench`
2. `whisper-cli -m ggml-large-v3-turbo.bin -f samples/jfk.wav`. The transcript must be right and the log must show ROCm0.
3. `whisper-server --lazy-load --idle-timeout 60 -m <model>`. Check `/health` says `unloaded`, POST `/inference`, watch VRAM rise, `POST /unload`, and watch it fall. Then send another request and wait 60 s.
4. `whisper-bench -m <model> -t 8` with the default build and with `-DGGML_HIP_GFX906_MAX_ILP=OFF`. Keep whichever is faster.
5. Update the "work in progress" note in the README with the result.

## Traps

- whisper-server has no login. Keep it on localhost behind Argos.
- Self-hosted CI jobs stay queued forever here.
- Merge upstream with a merge commit. No IP addresses, server paths or tokens in this public repo.
