# Cryptography dependency maintenance — 2026-12-16

Product version: 1.0.1. Baseline: `6c25cad02fa68b4b219e9e2497b2bffefb699d6f`.

Scheduled CodeQL run 49669356406 failed during locked NuGet restoration because Microsoft.IdentityModel.Tokens pulled Microsoft.Bcl.Cryptography 10.0.2. NU1903 correctly blocked GHSA-jhxf-6qff-p2jg (CVE-2026-128145); this was a dependency finding, not a completed C# analysis. The advisory identifies 10.0.16 as the patched 10.x package.

The API now directly references centrally versioned Microsoft.Bcl.Cryptography 10.0.16. API and foundation lockfiles preserve the patched resolution without disabling auditing or warnings-as-errors. VERSION, assembly metadata, README and changelog advance to 1.0.1.

Verification against the updated source:

- Locked restoration of the foundation project and API passed.
- Release build of the foundation project, API and custody core passed with zero warnings/errors.
- `dotnet list apps/api/Fylkren.Api.csproj package --vulnerable --include-transitive` reported no vulnerable packages against the configured NuGet source.
- `node tools/run-foundation-tests.mjs` passed against a disposable PostgreSQL container, including cryptographic agility, federation signatures, authorization, activity, preservation and lifecycle controls. The harness removed the container afterward. Detailed local output is temporary and is not committed.
- `pnpm check:version` and `pnpm check:docs` passed; offline documentation reports 1.0.1.

No customer deployment was changed. This verifies NuGet dependencies, not installed host/container runtime patch levels; CVE-2026-128145 also lists affected .NET runtimes. Deployment maintenance must use patched runtime images. Mandatory Quality and CodeQL checks gate main promotion.
