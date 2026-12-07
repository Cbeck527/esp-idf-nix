# esp-idf-nix

Nix flake for reproducible [ESP-IDF](https://github.com/espressif/esp-idf) development.

It provides:

- Espressif toolchains for Xtensa and RISC-V targets
- An ESP-IDF-aware Python environment
- A packaged ESP-IDF tree with `idf.py` ready to use
- Reusable library helpers for downstream flakes
- `eim`, the ESP-IDF Installation Manager CLI
- Separate project templates for the supported major release lines

Current major aliases:

- `v5` -> `5.5.6`
- `v6` -> `6.1.1`

> [!NOTE]
> The `v6` alias and template now track the ESP-IDF 6.1 release line instead
> of 6.0. This is a minor ESP-IDF release, so review the
> [v6.1 release notes](https://github.com/espressif/esp-idf/releases/tag/v6.1)
> before moving. To stay on 6.0, pin it with
> `mkEspIdfEnv { version = "6.0.3"; }`. CI builds and caches only the alias
> targets, so 6.0.3 may build locally.

> [!WARNING]
> **Breaking change:** ESP-IDF 5.5.4 is no longer registered in this flake
> because of published security vulnerabilities, including an
> [OpenThread Border Router out-of-bounds write](https://github.com/espressif/esp-idf/security/advisories/GHSA-c26h-gm53-qg83),
> a [WebSocket server NULL-pointer dereference](https://github.com/espressif/esp-idf/security/advisories/GHSA-3j8v-xgrq-5vg8),
> and ESP-TEE secure-service flaws
> ([CVE-2026-45328](https://nvd.nist.gov/vuln/detail/CVE-2026-45328),
> [CVE-2026-45329](https://nvd.nist.gov/vuln/detail/CVE-2026-45329)).
> 5.5.6 also fixes an ESP-TEE privilege-boundary flaw
> ([CVE-2026-113780](https://www.cve.org/CVERecord?id=CVE-2026-113780)) that
> affects every release before it, which is why this flake skips 5.5.5.
> `mkEspIdfEnv { version = "5.5.4"; }` now fails with
> `Unknown ESP-IDF version 5.5.4`. Move to `5.5.6` or use the `v5` alias.
> Projects on the `v5` alias or template move to 5.5.6 automatically.

> [!WARNING]
> **Breaking change:** ESP-IDF 6.0, 6.0.1, and 6.0.2 are no longer registered
> in this flake because of an
> [OpenThread Border Router out-of-bounds write](https://github.com/espressif/esp-idf/security/advisories/GHSA-c26h-gm53-qg83)
> that affects 6.0 through 6.0.2 and is fixed in 6.0.3.
> `mkEspIdfEnv { version = "6.0.2"; }` now fails with
> `Unknown ESP-IDF version 6.0.2`. Move to `6.0.3`, or to `6.1.1` through the
> `v6` alias.
> 6.0.3 is still affected by an
> [ESP-TEE privilege-boundary flaw](https://github.com/espressif/esp-idf/security/advisories/GHSA-49x8-xqjg-2pjg)
> on ESP32-C5, C6, C61, and H2; its fix ships in the unreleased 6.0.4.

> [!WARNING]
> **Breaking change:** ESP-IDF 6.1 is no longer registered in this flake
> because of an
> [ESP-TEE privilege-boundary flaw](https://github.com/espressif/esp-idf/security/advisories/GHSA-49x8-xqjg-2pjg)
> ([CVE-2026-113780](https://www.cve.org/CVERecord?id=CVE-2026-113780))
> on ESP32-C5, C6, C61, and H2 that is fixed in 6.1.1.
> `mkEspIdfEnv { version = "6.1"; }` now fails with
> `Unknown ESP-IDF version 6.1`. Move to `6.1.1` or use the `v6` alias.
> Projects on the `v6` alias or template move to 6.1.1 automatically.
> Although 6.1.1 is a bugfix release, it has breaking changes, including an
> HTTP server request body cap, BLE Audio and BLE ISO API changes, Key Manager
> removal on ESP32-C5, P4, and S31, and a new `MAC_EXT` byte order on C5 and
> H21. Review the
> [v6.1.1 release notes](https://github.com/espressif/esp-idf/releases/tag/v6.1.1)
> before updating.

## Quick Start

### Scaffold a new project

```sh
mkdir my-esp32-project
cd my-esp32-project

nix flake init -t github:Cbeck527/esp-idf-nix#v5
# or:
# nix flake init -t github:Cbeck527/esp-idf-nix#v6

nix develop
idf.py set-target esp32
idf.py build
```

The generated project uses the packaged ESP-IDF shell for its chosen major version.
The packaged SDK retains deterministic Git metadata because upstream `idf.py`
reads Git revision information; `version.txt` alone is insufficient.

### Use the binary cache

The flake and both project templates configure the public
[`esp-idf-nix` Cachix cache](https://esp-idf-nix.cachix.org). Accept the cache settings
when Nix prompts, or use `nix develop --accept-flake-config`.

For existing projects, flakes that use `esp-idf-nix` as an input, or system-wide
setup:

```sh
cachix use esp-idf-nix
```

Alternatively, add these settings to your Nix configuration:

```ini
extra-substituters = https://esp-idf-nix.cachix.org
extra-trusted-public-keys = esp-idf-nix.cachix.org-1:6qHkAxmub00GqSujpkTqbL3XZvT6d4g8/13FcL+wrpQ=
```

The cache is public, so downloads need no token. Templates follow this flake's
locked nixpkgs revision to match the packages built by CI. Overriding nixpkgs,
applying overlays, or selecting a release that CI does not build can require local
builds. Nix builds any paths missing from the cache as usual.

### Try the flake directly

```sh
# Default shell (latest supported major)
nix develop github:Cbeck527/esp-idf-nix

# Full shells
nix develop github:Cbeck527/esp-idf-nix#v5
nix develop github:Cbeck527/esp-idf-nix#v6

# Tools-only shells
nix develop github:Cbeck527/esp-idf-nix#v5-tools
nix develop github:Cbeck527/esp-idf-nix#v6-tools

# Standalone ESP-IDF Installation Manager CLI
nix run github:Cbeck527/esp-idf-nix#eim -- --help
```

## Use in Your Own `flake.nix`

All library helpers accept an optional `pkgs` argument so downstream flakes can preserve their own overlays and nixpkgs configuration.

Use `mkEspIdfEnvForMajor` when you want to stay on the latest registered release for a major line:

```nix
{
  inputs = {
    esp-idf-nix.url = "github:Cbeck527/esp-idf-nix";
    nixpkgs.follows = "esp-idf-nix/nixpkgs";
  };

  outputs =
    { nixpkgs, esp-idf-nix, ... }:
    let
      supportedSystems = [
        "x86_64-linux"
        "aarch64-linux"
        "aarch64-darwin"
      ];

      forAllSystems = nixpkgs.lib.genAttrs supportedSystems;
    in
    {
      devShells = forAllSystems (
        system:
        let
          pkgs = import nixpkgs { inherit system; };

          env = esp-idf-nix.lib.mkEspIdfEnvForMajor {
            inherit
              pkgs
              system
              ;
            major = "6";
          };
        in
        {
          default = env.devShells.full;
        }
      );
    };
}
```

If you want a specific registered release instead of a floating major alias, use `mkEspIdfEnv` with an explicit `version`.

## Exact Version Selection

`mkEspIdfEnvForMajor` resolves `v5` and `v6` through `lib.latestByMajor`.

```nix
env = esp-idf-nix.lib.mkEspIdfEnvForMajor {
  pkgs = import nixpkgs { system = "aarch64-darwin"; };
  system = "aarch64-darwin";
  major = "6";
};
```

`mkEspIdfEnv` is the pure exact-version path for registered releases or explicit metadata.

```nix
env = esp-idf-nix.lib.mkEspIdfEnv {
  system = "aarch64-darwin";
  version = "5.5.6";
};
```

When a project needs custom Nixpkgs configuration, this complete v5 example
includes the `ecdsa` exception required by the pinned v5 Python dependencies:

```nix
env = esp-idf-nix.lib.mkEspIdfEnv {
  pkgs = import nixpkgs {
    system = "aarch64-darwin";
    config.allowInsecurePredicate = pkg: (pkg.pname or "") == "ecdsa";
  };
  system = "aarch64-darwin";
  version = "5.5.6";
};
```

For a release that is not registered in `lib.knownVersions`, pass the exact
source hash, constraints snapshot, and tools manifest you keep beside your
flake directly to `mkEspIdfEnv`. The version still has to belong to a
supported Python profile (currently ESP-IDF 5.5, 6.0, or 6.1); adding another
release line requires a maintainer to add and validate its profile.

To inspect the exact packages for a registered version:

```sh
nix eval --impure --json --expr '
  let
    flake = builtins.getFlake (toString ./.);
  in
  builtins.attrNames (
    (flake.lib.mkEspIdfEnv {
      system = builtins.currentSystem;
      version = "6.1.1";
    }).packages
  )
'
```

## Versioned Tools and Packages

The top-level flake exposes versioned packages for version-dependent artifacts:

- `esp-idf-v5`, `esp-idf-v6`
- `xtensa-esp-elf-v5`, `xtensa-esp-elf-v6`
- `xtensa-esp-elf-gdb-v5`, `xtensa-esp-elf-gdb-v6`
- `riscv32-esp-elf-v5`, `riscv32-esp-elf-v6`
- `riscv32-esp-elf-gdb-v5`, `riscv32-esp-elf-gdb-v6`
- `openocd-esp32-v5`, `openocd-esp32-v6`
- `esp32ulp-elf-v5`, `esp32ulp-elf-v6`
- `esp-rom-elfs-v5`, `esp-rom-elfs-v6`

Examples:

```sh
nix build .#esp-idf-v6
nix build .#openocd-esp32-v6
nix build .#xtensa-esp-elf-v5
```

Unversioned packages remain available only for artifacts that are not tied to an ESP-IDF major:

- `eim`
- `prefetch-version`

## Manage Your Own ESP-IDF Install With EIM

`eim` is useful if you want Espressif-managed installations outside the Nix store. This is separate from the Nix-packaged `esp-idf` output.

```sh
nix run github:Cbeck527/esp-idf-nix#eim -- --help
nix run github:Cbeck527/esp-idf-nix#eim -- install --idf-versions 5.5.6 --path "$HOME/esp"
nix run github:Cbeck527/esp-idf-nix#eim -- list
nix run github:Cbeck527/esp-idf-nix#eim -- select 5.5.6
```

## Python and tool state

Every shell uses one Nix-managed Python environment. It exports
`IDF_PYTHON_ENV_PATH` and sets
[`IDF_PYTHON_CHECK_CONSTRAINTS=no`](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-guides/tools/idf-tools.html#custom-installation); the effective
ESP-IDF constraints are immutable store files and are checked explicitly by
the flake's Nix acceptance checks. `IDF_TOOLS_PATH` is honored when supplied,
and otherwise defaults to `~/.espressif`. Component-manager profiles therefore
remain writable and persist across shell sessions.

The current Python profiles contain four deliberate constraint relaxations:
`cryptography>=2.1.4`, `click>=7.0`, `pyparsing>=3.1.0`, and
`esp-idf-nvs-partition-gen>=0.1.9`. Nix checks require each upstream line to be
present exactly once before producing the immutable effective constraints;
maintainers adding a new ESP-IDF line must add its profile and validate that
profile's effective constraints.

The tools-only shell supplies the compilers and Python tools while leaving
your SDK checkout in `IDF_PATH`. Invoke that checkout explicitly when needed:

```sh
export IDF_PATH="$HOME/src/esp-idf"
nix develop github:Cbeck527/esp-idf-nix#v6-tools --command \
  python "$IDF_PATH/tools/idf.py" build
```

To add project tools, extend the exported shell while preserving its
environment and initialization:

```nix
devShells.default = esp-idf-nix.devShells.${system}.v5.overrideAttrs (old: {
  # Keep the exported SDK variables and shell hook, then add one package.
  nativeBuildInputs = old.nativeBuildInputs ++ [ pkgs.hello ];
});
```

## Add a New ESP-IDF Version

Use the helper to prefetch the source hash and write upstream snapshots (run from the repository root):

```sh
nix run github:Cbeck527/esp-idf-nix#prefetch-version -- 5.5.5
```

Then:

- add the exact release to `data/versions.nix`
- check in `data/tools/v<version>.json` and `data/constraints/v<version>.txt`
- update `latestByMajor."5"` or `latestByMajor."6"` if that release should become the new `v5` or `v6` alias

See [data/README.md](./data/README.md) for the exact workflow.

## Supported Platforms

- `x86_64-linux`
- `aarch64-linux`
- `aarch64-darwin`

## CI and Cache Publishing

[GitHub Actions](.github/workflows/build.yml) builds every exported package and
enters every development shell on native runners for all supported platforms:

| Nix system | GitHub runner |
| --- | --- |
| `x86_64-linux` | `ubuntu-24.04` |
| `aarch64-linux` | `ubuntu-24.04-arm` |
| `aarch64-darwin` | `macos-15` |

Once the checks pass, pushes to `main` in `Cbeck527/esp-idf-nix` publish every package,
everything the development shells need, and the check results to Cachix. Pull
requests build with read-only cache access. The workflow also
supports manual runs; it evaluates the package and shell graph, then runs the
runtime, archive, profile-state, EIM help, and per-target firmware checks.
Only runs on the upstream `main` branch publish.

The free Cachix plan stores 5 GiB and evicts the least recently used paths beyond
that. To keep every shell for every platform inside the limit, CI compresses with
`xz -9` instead of Cachix's default `zstd -2`, and does not publish build inputs
such as upstream archives or Python wheels. Compressing a new toolchain takes tens
of minutes, so a run that publishes one is slow.

Every CI runner uses `sandbox = true` with `sandbox-fallback = false`. Reproduce
the acceptance check locally with the same settings:

```sh
nix --option sandbox true --option sandbox-fallback false flake check \
  --no-write-lock-file --print-build-logs
```

To enable publishing, create a per-cache Cachix token with write access to
`esp-idf-nix`, then add it as the repository Actions secret `CACHIX_AUTH_TOKEN` under **Settings →
Secrets and variables → Actions**. Publishing jobs fail with a setup message if the
secret is missing. Run **Build and cache** on `main` after adding the secret to
populate the cache.

## Amp Orbs

`.agents/setup` prepares every development shell and the `eim` and
`prefetch-version` tools from `flake.lock`, using the public binary cache when
available. Nix profiles retain these dependencies for orb snapshots and warm
setup runs. No cache credentials are required.

New login shells in this repository (including non-interactive agent shells)
automatically activate the default full ESP-IDF environment. Use
`nix develop .#v5` or `nix develop .#v6` to explicitly select a release line.
`.agents/resume` only checks that the cached environment exists; it does not
install dependencies. Setup changes take effect for future project orbs after
they reach the project's default branch.

## Troubleshooting

### `IDF_PATH` is not set

You are in a tools-only shell. Either:

- set `IDF_PATH` to your own ESP-IDF checkout
- or use a full shell such as `nix develop .#v5` or `nix develop .#v6`

### `mkEspIdfEnv` says a version is unknown

That version is not in `lib.knownVersions`, and you did not pass explicit metadata.

Use one of these options:

- add the version to your own checked-in metadata and call `mkEspIdfEnv`
- pass `srcHash`, `constraintsFile`, and `toolsJson` directly

## License

The original Nix expressions, scripts, project templates, and documentation in this
repository are licensed under the [MIT License](LICENSE).

Vendored metadata under `data/tools/` and `data/constraints/` is third-party
material; see [metadata provenance and licensing](data/README.md#provenance-and-licensing).

ESP-IDF, the toolchains, and other packages fetched by this flake retain their own
upstream licenses.
