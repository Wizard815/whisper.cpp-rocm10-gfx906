# HANDOFF: whisper.cpp-rocm10-gfx906

State on 2026-12-24.

## What this is

Fork of ggml-org/whisper.cpp for gfx906 on ROCm 10. Fork-only code: `--lazy-load`, `--idle-timeout`, `POST /unload`, a correct `GET /health` in `examples/server/server.cpp`, and the max-ilp compiler flag for HIP. Default branch: `master`.

## State

- `master` = `8b33588a9`, synced to upstream `c331e9c` on 2026-12-12. It was 0 commits behind on 2026-12-20. No open pull requests.
- **The GPU path has never been run on gfx906.** The load/unload lifecycle was tested on CPU only.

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
