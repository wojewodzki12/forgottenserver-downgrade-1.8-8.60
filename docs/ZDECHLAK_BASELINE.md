# ZDECHLAK Engine 8.60 — Baseline 001

## Source and reproducibility

- Repository: `wojewodzki12/forgottenserver-downgrade-1.8-8.60` (fork of `Mateuzkl/forgottenserver-downgrade-1.8-8.60`).
- Audited starting point: `fe8c6d52a09914fa722fb3d6c0a22022d2209375` (2026-12-02).
- Protocol: Tibia 8.60. Target build environment: Ubuntu 24.04 x86_64.
- License: GPL-2.0; retain notices and check any third-party code or game assets separately.
- Build: reuse `.github/workflows/build.yml` (patched Lua 5.5, GCC, CMake, CTest, dependency check).
- A successful CI build establishes build/test status **only**; not crash resistance, security, gameplay parity, or production fitness.

## Deployment boundary

The current development VPS (`game.zdechlak.pl`) also runs the ZDECHLAK platform and Roogaard services, with approximately 1 vCPU / 1 GiB RAM. **Do not** build or automatically start game-server binaries on that machine from this repository.

1. Run Linux CI on GitHub Actions and retain build diagnostics and the binary artifact.
2. Review exact artifact and its runtime shared-library dependencies before copying anything to a host.
3. Stage future test instances under a dedicated non-root service account, separate paths, private database and dedicated bind address/port; keep the instance stopped until explicitly commissioned.
4. Benchmark CPU, RSS, startup/shutdown, packet handling, persistence, reconnect, and multi-instance isolation before calling the engine stable.
5. Define mode-specific content separately from the engine; avoid coupling TFS to the platform's PostgreSQL account database.

## Initial acceptance gates

- [ ] CI compiled on Ubuntu 24.04 x86_64 from this fork
- [ ] CTest passes and uploaded binary has no missing shared libraries
- [ ] Third-party dependencies and GPL obligations reviewed
- [ ] Clean start/stop with a dedicated test database and minimal content
- [ ] 50 / 100 concurrent player load trials on appropriately sized infrastructure
- [ ] Long-running soak test and restart / crash recovery drills
- [ ] Isolation between independently configured event instances

Do not issue a public game port or configure billing until these gates and the corresponding product safeguards are met.
