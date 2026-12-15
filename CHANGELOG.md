# Changelog

## Unreleased

Moves to `Quonfig.Sdk` 3.0.0 (qfg-8seuf.29.14). Not released yet; because the
provider exposes `Quonfig.Sdk` types, the next release is a major.

### BREAKING

- **Requires `Quonfig.Sdk` 3.0.0** (was 2.3.0). The SDK types the provider
  exposes now come from 3.x: `GetClient()` returns the 3.0 `IQuonfig` (which
  gains `IsReady`, `WaitForReadyAsync` and `FlushAsync`), and
  `QuonfigProviderOptions.ConfigureClient` / `OnInitFailure` take the 3.0
  `QuonfigOptions` / `OnInitFailure`. Code that uses `Quonfig.Sdk` directly
  next to the provider must follow the SDK's 3.0 upgrade notes (the 4-argument
  `Value` constructor, `Value.DecryptWith`, `Resolver`'s `keyResolver` and
  `AesGcmCompat` are gone).

### Changed

- `Quonfig.Sdk` 3.0 drops the old `decryptWith` secrets format. A value that
  still carries `decryptWith` is now served as its stored value instead of
  failing with `GENERAL`; qf1 values in `secrets/` are the only secrets
  format. Move any remaining `decryptWith` value to `secrets/` with the CLI.
- Readiness comes from `IQuonfig.IsReady` / `WaitForReadyAsync` (new in
  `Quonfig.Sdk` 3.0) instead of a cast to the concrete client, so a custom
  `IQuonfig` that is not ready also returns your default with
  `PROVIDER_NOT_READY`.
- The SDK's new `ErrorCode.ProviderNotReady` maps to OpenFeature
  `PROVIDER_NOT_READY` (it was unknown and would have been `GENERAL`).
- No change to reasons or error codes for a ready client.

## 2.5.0 - 2026-12-02

Minor release because the `Quonfig.Sdk` floor moved (qfg-8seuf.24).

### Changed

- **Requires `Quonfig.Sdk` 2.3.0 or later** (was 2.2.0). 2.3.0 is the first
  release that reads secrets stored in the workspace's `secrets/` directory
  (qf1), so the provider can now serve those values: a secret resolves as a
  string, decrypted with the keys in your `QUONFIG_KEYSET*` env vars.
- **Old-format (`decryptWith`) values no longer decrypt**, same as in
  `Quonfig.Sdk` 2.3.0. Such a value returns your default with reason `ERROR`
  and error type `GENERAL`, like any other decryption failure. Move secrets to
  `secrets/` (qf1) with the CLI.

## 2.4.0 - 2026-11-12

Minor release because the `Quonfig.Sdk` floor moved (qfg-ln7d).

### Changed

- **Requires `Quonfig.Sdk` 2.2.0 or later** (was 2.1.0). 2.2.0 is the first
  release whose details API reports a malformed value with its own
  `ErrorCode.ParseError`.
- **`PARSE_ERROR` comes straight from the SDK.** The provider maps
  `ErrorCode.ParseError` to `PARSE_ERROR` directly and no longer re-reads a
  `TYPE_MISMATCH` result through the throwing plain getter to tell a malformed
  value from a value of another type. A malformed stored or ENV_VAR int, double
  or duration is still `PARSE_ERROR`, now under every `OnNoDefault` policy (the
  re-read only worked under `OnNoDefault.Throw`). A config of another type is
  still `TYPE_MISMATCH`. The run-time name match for `ParseError` is gone too.
- A custom `IQuonfig` is now taken at its word: a `TypeMismatch` it reports is
  `TYPE_MISMATCH`, with no extra plain-getter read.

## 2.3.0 - 2026-10-29

### Added

- **An SDK `ParseError` code passes straight through as `PARSE_ERROR`**
  (qfg-wg1n). When `Quonfig.Sdk` reports a malformed value (a stored int
  `"twelve"`, an unparseable ENV_VAR, a malformed stored duration) with its own
  `ParseError` error code, the provider returns your default with reason
  `ERROR` and error type `PARSE_ERROR` directly, with no extra read, and so
  under every `OnNoDefault` policy. `Quonfig.Sdk` 2.1 has no such code yet:
  with it the provider keeps the 2.1.0 behavior (the re-read that tells a
  malformed value from a value of another type). The code is matched by name
  at run time, so this release still requires only `Quonfig.Sdk` 2.1.0. Any
  other error code the provider does not know is still `GENERAL`.

### Fixed

- **`GetObjectValueAsync` on a `string_list` config no longer logs a
  type-mismatch warning** (qfg-tzby). The provider reads the config once
  through `IQuonfigDetailsReader.EvaluateDetails`, which names its stored type,
  and returns a `json` config as a parsed `Value` or a `string_list` as a list
  of strings, so neither probes the other type and each is counted once in
  telemetry. Other config types are still `TYPE_MISMATCH`. A custom `IQuonfig`
  that does not implement `IQuonfigDetailsReader` keeps the json-then-string_list
  reads.

## 2.2.0 - 2026-10-29

### Fixed

- **`GetStringValueAsync` on a `duration` config returns its stored ISO 8601
  text again** (qfg-177f, integration-test-data
  `tests/openfeature/openfeature.yaml` Case 2): reason `STATIC`, or
  `TARGETING_MATCH` / `SPLIT` when a rule picks it, with the variant and
  metadata, as in 1.x, openfeature-go and the shared OpenFeature cases. 2.0 and
  2.1 returned your default with `TYPE_MISMATCH`. The text is returned exactly
  as stored (`"PT90S"` stays `"PT90S"`). A malformed stored or ENV_VAR duration
  (for example `"30s"`) still returns your default with `PARSE_ERROR`, and
  `GetIntegerValueAsync` / `GetDoubleValueAsync` / `GetObjectValueAsync` on a
  duration are still `TYPE_MISMATCH`. Reading a duration as a string no longer
  logs a type-mismatch warning.

### Changed

- Requires `Quonfig.Sdk` 2.1.0 (was 2.0.0). String resolution reads through its
  new `IQuonfigDetailsReader.EvaluateDetails`, so a string, log_level or duration config is
  evaluated and counted in telemetry once per resolution. A custom `IQuonfig`
  passed to the provider that does not implement `IQuonfigDetailsReader` keeps
  the 2.1 behavior (a duration read as a string is `TYPE_MISMATCH`).

## 2.1.0 - 2026-10-28

### Changed

- **A malformed value now reports `PARSE_ERROR` instead of `TYPE_MISMATCH`**
  (qfg-9xsl, integration-test-data `tests/openfeature/openfeature.yaml` Case 6).
  A value that has the requested type but does not parse returns your default
  with reason `ERROR` and error type `PARSE_ERROR`: a stored int `"twelve"` or
  double `"abc"` read with `GetIntegerValueAsync` / `GetDoubleValueAsync`, an
  int or double ENV_VAR set to an unparseable string, and a malformed stored
  duration (for example `"30s"`) read with `GetStringValueAsync`. A read with
  the resolver for another type is still `TYPE_MISMATCH`, and a valid duration
  read as a string still is too.
- `Quonfig.Sdk` 2.0 reports both failures as `TypeMismatch` on `Get*Details`.
  The provider tells them apart with one extra read on the type-mismatch path
  only: the SDK's plain typed getter, called with no default, raises
  `QuonfigCoercionException` for an unparseable value and
  `QuonfigTypeMismatchException` for a value of another type. That signal
  needs the client's default `OnNoDefault.Throw` policy; under `Warn` or
  `Ignore` a malformed value still reports `TYPE_MISMATCH`. The extra read logs
  nothing new (the SDK warns once per key).

## 2.0.0 - 2026-10-27

**BREAKING / UPGRADE (major, qfg-zvyy.8).** Requires `Quonfig.Sdk` 2.0.0 (was
1.10.0), the cross-SDK typed-getter contract. The provider passes the SDK's
`Get*Details` results through, so provider users inherit the contract below.
One provider fix rides along (object resolution order, see Changed).

### UPGRADE to 2.0

A value the resolver cannot read as its type returns your default with reason
`ERROR` and error type `TYPE_MISMATCH`. Strings are never coerced, and the only
number conversions are exact ones. What changes for provider users:

- **`GetStringValueAsync` on a `duration` config returns your default with
  `TYPE_MISMATCH`.** 1.x returned the ISO 8601 text (for example `PT30S`).
  Durations have no OpenFeature read path now: read them with
  `provider.GetClient()?.GetDuration(key)`. `GetDoubleValueAsync` on a duration
  already returned your default.
- **`GetDoubleValueAsync` on an int config returns the value** (`30` ->
  `30.0`). 1.x returned your default.
- **`GetIntegerValueAsync` on a double config returns the value when it is
  whole and within +/-(2^53-1)** (`3.0` -> `3`). 1.x returned your default. A
  fractional, unsafe or huge double (`3.9`, `2^53`, `1e300`) still returns your
  default with `TYPE_MISMATCH`; it is never truncated.
- **A malformed stored int or double (for example `"twelve"`) returns your
  default with `TYPE_MISMATCH`.** 1.x loaded it as `0`, so every read silently
  got `0`.
- **A malformed ENV_VAR value returns your default with `TYPE_MISMATCH`.** 1.x
  reported `GENERAL`. An unset ENV_VAR and a decryption failure still report
  `GENERAL`.
- **One warning per key.** `Quonfig.Sdk` now logs one `Warning` per key per
  client when a read returns your default because of a type mismatch, a
  malformed value, an unset ENV_VAR or a decryption failure. The line names the
  key and the types, never the value. A type mismatch was silent before.
- Unchanged, and now pinned by tests: a stored `"true"`/`"false"` read as a
  boolean, `"3"` read as a number, an int or bool read as a string, an int read
  as a boolean, and a string or bool read as an object all return your default
  with `TYPE_MISMATCH`.
- If you call the native client through `GetClient()`, see the `Quonfig.Sdk`
  2.0.0 CHANGELOG "UPGRADE to 2.0": with no `defaultValue` under
  `OnNoDefault.Throw`, a wrong-type read now throws the new
  `QuonfigTypeMismatchException`.

### Changed

- **Object resolution reads `json` first, then `string_list`.** 1.x read
  `string_list` first and fell back to `json`. Under `Quonfig.Sdk` 2.0 that
  first probe logged a spurious type-mismatch warning for every valid `json`
  object read. The results are unchanged. A `string_list` read through
  `GetObjectValueAsync` still logs one warning per key for the `json` probe,
  since the SDK has no public way to learn a config's type without a typed
  read.

### Tests

- New `TypedGetterContractTests` (30 tests) drive the real provider through the
  OpenFeature client against the integration-test-data `getter.contract.*`
  fixtures. 8 fail on `Quonfig.Sdk` 1.10.0; on 2.0.0 one fails until the
  object-resolution fix above. All pass on 2.0.0 with the fix.
- CI and Release pin integration-test-data `v2026.10.26` (was `v2026.05.20`),
  which carries the `getter.contract.*` fixtures.

## 1.6.0 - 2026-10-23

Requires `Quonfig.Sdk` 1.10.0 (size caps, `callback_errors_total`). This release
bumps the `Quonfig.Sdk` dependency from `1.8.1` through `1.9.0` to `1.10.0` and
maps its init-failure modes onto provider status. The provider's own API gains
two options and is otherwise unchanged.

- **Changed: bump `Quonfig.Sdk` to `1.10.0` (size caps, `callback_errors_total`).**
  From `Quonfig.Sdk` 1.10.0: an SSE event over 4 MiB or a `/api/v2/configs` body
  over 16 MiB is refused as a failed stream attempt or fetch instead of read into
  memory (qfg-6vno.20.6), and a throw from an `OnConfigChange` or
  `OnConnectionStateChange` handler is logged at Error (was Warning) and counted
  in the internal `quonfig_sdk_callback_errors_total` counter (qfg-6vno.21). Real
  workspaces are far below the caps. See the `Quonfig.Sdk` 1.10.0 CHANGELOG.
- **Changed: bump `Quonfig.Sdk` from `1.8.1` to `1.9.0` and map its init-failure
  modes onto provider status (qfg-9p4i.12).** Spec:
  `project/plans/2026-10-05-init-failure-design.md` B.5. **UPGRADE: when
  delivery is unreachable at startup, `InitializeAsync` now retries for
  `InitTimeout` (10 s by default) before it fails, instead of failing within
  milliseconds.** A healthy start is unchanged.
  - **New options `QuonfigProviderOptions.OnInitFailure` and `InitTimeout`.**
    They pass through to the wrapped client. `null` (the default) keeps the SDK
    defaults (`Fail`, 10 s). Setting them through `ConfigureClient` still works.
  - **`Fail` (default): the provider keeps the client.** `InitializeAsync`
    still throws (now `QuonfigInitException`) and the status is `ERROR`. Before,
    the provider dropped the client, so it stayed in `ERROR` forever. Now the
    kept client keeps retrying, and when delivery comes back the provider emits
    `PROVIDER_READY` and the status becomes `READY`. `GetClient()` returns that
    client after a failed init.
  - **`Continue` reports `ERROR`, not `READY`.** `InitializeAsync` returns, then
    the provider emits a non-fatal `PROVIDER_ERROR`, since every evaluation is a
    code default. It emits `PROVIDER_READY` when the client heals.
  - **`Wait`:** `InitializeAsync` blocks until the first config, so the status is
    `NOT_READY` until then, then `READY`.
  - **Not-ready evaluations return `PROVIDER_NOT_READY`.** While the client has
    no config, every evaluation returns your default with error type
    `PROVIDER_NOT_READY` and reason `ERROR`.

## 1.5.1 - 2026-10-20

- Bump the `Quonfig.Sdk` dependency from `1.8.0` to `1.8.1`. `Quonfig.Sdk`
  1.7.0 and 1.8.0 required `System.Collections.Immutable >= 10.0.12` (an
  unintended Dependabot bump), so this provider 1.4.0 and 1.5.0 forced that
  package onto every consumer too. 1.8.1 lowers the requirement back to
  `8.0.0`. No change to this provider's API or behavior.

## 1.5.0 - 2026-10-20

- Bump the `Quonfig.Sdk` dependency from `1.7.0` to `1.8.0`. No change to this
  provider's own public API, but `Quonfig.Sdk` 1.8.0 changes connection timing
  that you can see through this provider, so this is a minor release:
  - **UPGRADE: the stream counts as connected at its first frame, not at the
    200 response (qfg-goi1.10.41, qfg-goi1.10.9).** The SDK's connection state
    (`GetClient().ConnectionState` and `OnConnectionStateChange`), the
    reconnect backoff and the fallback poller now treat a stream as connected
    only once it delivers a config envelope or a keepalive. Against Quonfig's
    servers the two arrive together, so you should see no difference. Behind a
    proxy that sends 200 headers early, `Connected` is reported up to one
    keepalive interval (30 s) later. A stream that closes before any frame is
    now a failed attempt: the reconnect delay grows and the fallback poller
    takes over after its usual 120 s threshold, so `ProviderConfigurationChanged`
    events keep flowing from polled config instead of the provider sitting on
    stale config behind a reconnect loop.
  - **Fixed: the stream reconnect backoff caps at 30 s, jitter included
    (qfg-n3nr).** It capped at 60 s with +/-20% jitter, so after a long stream
    outage the next reconnect could land up to 72 s after the server came back.
  - **Fixed: `GetClient().ConnectionState` no longer reads `Connected` right
    after initialization, before any stream exists.** In HTTP mode with a
    stream configured it now reads `Initializing` until the stream delivers its
    first frame. Datadir and datafile modes still read `Connected` once config
    is installed. `ProviderReady` timing is unchanged: it still fires when the
    initial config is installed.

## 1.4.0 - 2026-10-16

- Bump the `Quonfig.Sdk` dependency from `1.6.0` to `1.7.0`. No change to this
  provider's own public API, but `Quonfig.Sdk` 1.7.0 changes behavior that
  OpenFeature users see through this provider, so this is a minor release:
  - **UPGRADE: rule operators follow the canonical cross-SDK semantics
    (qfg-goi1.5.5).** Pass dates in the evaluation context as epoch
    milliseconds (a number or an all-digit string) or ISO 8601 / RFC3339 with
    `Z` or a numeric offset. Three rules change who matches: a `bool` context
    value now reads `"true"` / `"false"` for string operators such as
    `PROP_IS_ONE_OF` (a `["True"]` workaround list stops matching; make it
    lowercase), `PROP_SEMVER_*` accepts abbreviated versions such as `"4.1"`,
    and `PROP_BEFORE` / `PROP_AFTER` no longer parse date-only, offset-less or
    free-form date strings, so those criteria stop matching. Whole-number
    `double` / `decimal` values read as plain digits (`1.0` -> `"1"`).
  - **UPGRADE: a rejected SDK key slows down instead of polling at the normal
    cadence (qfg-goi1.10.28).** After a fetch cycle where the primary answered
    401, 403, 404 or 410 and no leg returned 200/304, the SDK stops SSE and the
    60 s poller and sends one probe every 150-300 s until the key works again.
    It logs one `Error` on entry (status and host, never the key) instead of
    failing silently.
  - **Fixed: an SSE peer that accepts the connection but never sends response
    headers no longer wedges streaming forever (qfg-goi1.2.37).** Each connect
    now waits at most 90 s for headers, then reconnects with backoff, so
    `ProviderConfigurationChanged` events resume after a hung proxy or load
    balancer.
  - Docs: the SDK README describes the default `quonfig-user.email` dev-context
    injection and how to turn it off (qfg-goi1.2.41).

## 1.3.0 - 2026-10-09

- Bump the `Quonfig.Sdk` dependency from `1.5.0` to `1.6.0` to inherit the SDK
  quality program's Wave 0/1 fixes: bounded JSON telemetry counters, env-scoped
  `decryptWith` key evaluation, idle poller no longer busy-waits, copy-on-return
  getters and a regex match timeout (qfg-goi1.2.2, qfg-goi1.2.14, qfg-goi1.2.15,
  qfg-goi1.1.5, qfg-goi1.2.23, qfg-goi1.2.43). No change to this provider's own
  public API.

## 1.2.1 - 2026-10-02

- Fix: resolving a structure flag that does not exist now returns the default
  with `ErrorType.FlagNotFound` instead of throwing. `ResolveStructureValueAsync`
  calls `GetStringListDetails` / `GetJsonDetails` with no default, and in
  `Quonfig.Sdk` 1.2.0 those threw `QuonfigKeyNotFoundException` under the default
  `OnNoDefault.Throw`. Bumps the `Quonfig.Sdk` dependency from `1.2.0` to `1.5.0`,
  where `Get*Details` never throw (qfg-2agi.12). No change to this provider's own
  public API.

## 1.2.0 - 2026-07-08

- Bump the `Quonfig.Sdk` dependency from `1.1.0` to `1.2.0` to inherit its
  telemetry and configuration work: runtime telemetry is now actually emitted by
  the live client (previously sdk-net constructed no `TelemetryReporter`, so it
  sent zero runtime telemetry — qfg-gxm6), `QUONFIG_BACKEND_SDK_KEY` /
  `QUONFIG_ENVIRONMENT` env-var fallbacks (qfg-2qcq.1), `QUONFIG_DOMAIN`-derived
  API/stream/telemetry URLs with the SSE stream following `ApiUrls`
  (qfg-41nh.27), and the additive `failover` telemetry event (qfg-41nh.18). All
  additive and backward-compatible with no new dependencies. No change to this
  provider's own public API — the behavior rides in via the SDK bump. Coordinated
  1.2.0 version stamp across the Quonfig SDK family.

## 1.1.0 - 2026-07-01

- Bump the `Quonfig.Sdk` dependency from `1.0.0` to `1.1.0` to inherit the
  secondary-delivery failover work: request hedging across primary/secondary
  api-delivery, the reject-older generation guard, and the `gen<=0` carve-out
  that unblocks clients talking to pre-watermark servers (qfg-7h5d). No change
  to this provider's own public API — the failover behavior rides in via the
  SDK bump. Coordinated 1.1.0 version stamp across the Quonfig SDK family.

## 1.0.0 - 2026-06-06

- **Stable 1.0.0 release.** The Quonfig OpenFeature provider for .NET is now declared
  stable and references `Quonfig.Sdk` 1.0.0. No API or behavior changes from 0.0.3 —
  this is a coordinated 1.0.0 version stamp across the entire Quonfig SDK family.

## 0.0.3 - 2026-06-02

- Bump the `Quonfig.Sdk` dependency from `0.0.2` to `0.0.3` to inherit dev-context injection default-on (qfg-bw7g.9, via qfg-bw7g.7). No change to this provider's behavior — dev-context lives below the OpenFeature layer, so OpenFeature users now get `quonfig-user.email` injection by default in local dev (gated on the `qfg login` token file; inert in production).

## 0.0.2 - 2026-05-29

- Bump the bundled `Quonfig.Sdk` dependency from 0.0.1 to 0.0.2 (qfg-z3xp).
  The 0.0.1 SDK predated the delivery-mode per-environment override fix
  (sdk-net 0.0.2, qfg-64m9/qfg-pinh), so in SDK-key/HTTP mode the provider
  resolved the wire payload's base `default` block and silently ignored the
  singular per-`environment` override. 0.0.2 parses the singular `environment`
  block and evaluates against the authoritative `meta.environment`. No provider
  code change — the fix rides in via the SDK bump.

## 0.0.1 - 2026-05-28

- Initial release of the Quonfig OpenFeature provider for .NET (qfg-3e6d).
- `QuonfigProvider : FeatureProvider` wrapping `Quonfig.Sdk` 0.0.1, constructed from a
  single `QuonfigProviderOptions` (SDK-key or datadir mode).
- All five OpenFeature resolve methods (boolean, string, integer, double, structure).
  `string_list` and `json` resolve via the structure method; `long` / `duration` /
  `log_level` remain on the native client via `GetClient()`.
- Forwards Quonfig's `Reason`, `Variant`, `ErrorCode`, and flag metadata onto
  `ResolutionDetails`; errors return the caller default with an `ErrorType` rather than
  throwing. Reason mapping is identical to the openfeature-go / -node / -ruby / -python
  providers.
- Context mapping: OpenFeature flat keys map to Quonfig namespaces by splitting on the
  first dot; `targetingKey` maps via `TargetingKeyMapping` (default `user.id`).
- Emits `PROVIDER_READY`, `PROVIDER_ERROR`, and `PROVIDER_CONFIGURATION_CHANGED`
  (matching openfeature-go). `PROVIDER_STALE` deferred to a follow-up.
