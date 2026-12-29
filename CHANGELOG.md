# Changelog

Every release of grav-cache, newest first. Each is a `vX.Y.Z` tag with a GitHub
release carrying its section; the `grav` line in `grav.toml` says which
compiler versions it builds with.

## Unreleased

## 0.4.0 (2026-12-29)

### Requirements

- Needs grav 1.25.0 or later.

### Changed

- Values are written with the standard library's `Json.write`, with no string made per value: about 18% fewer
  instructions. Apart from the fix below, the text is byte for byte the same.

### Fixed

- A whole number past 32 bits inside a cached list or map was cut to its low 32 bits, so it came back as another
  number. It is kept whole. (On its own, as the cached value, it always was.) Entries written before keep the wrong
  number until they expire or are put again.

## 0.3.0 (2026-12-29)

### Requirements

- Needs grav 1.24.0 or later.

### Added

- `many("a", "b")`, beside `many(["a", "b"])`, on `CacheRepository` and `Cache`.

### Fixed

- `OrbitCacheStore` on a named connection: `increment()`, `forget()` and dropping an
  expired key wrote to the default connection instead.
- `FileCacheStore`: `increment()`, `add()` and `forgetIfValue()` (so locks and the rate
  limiter) are atomic between threads and processes: four threads adding 400 ended at 348.
  An `increment()` in the very second a key expired could also keep it for ever.
- `MemoryCacheStore.get()` read the value after giving up its lock, while `increment()` on
  another thread could be replacing it.

### Performance

- Maps and arrays are written as JSON without building a JSON tree (same text): `put` of a
  map in memory 17 to 9 ms for 5,000 (median of 9). Reading one back costs what it did.

### Tests

- They start their own redis-server; without `REDIS_URL` they used the one on port 6379.

## 0.2.6 (2026-12-15)

- `MemoryCacheStore` no longer grows with every key it has ever held. It kept
  each new key in its eviction order and never took it out when the key was
  forgotten or expired (with the default `maxKeys = 0`, never at all), so a
  long-running app with changing keys (sessions, rate limits) grew without end:
  in a 1M-write soak at a constant 400k keys, RSS climbed 8 MB every 100k
  writes; it now stays flat. The order is kept only with `maxKeys`, and
  compacted when stale keys pile up.
- With `maxKeys`, a key forgotten and written again was evicted by its old
  place in the order (before keys written after it); it now goes by its new one.

## 0.2.5 (2026-12-09)

- Needs grav 1.15.0 or later: with 1.14, the standard library's `Pool` and
  `Locale` hid names of the packages' own.
- The library imports what it uses from other packages by name
  (`import { A, B } from "pkg"`), so a name a dependency adds in a later
  release cannot change what this package means (`grav lint`'s
  `explicit-imports`). Some checks read more plainly (`xs.isEmpty()`).
- Dependencies moved to their new releases: grav-orbit 0.3.2.

## 0.2.4 (2026-11-28)

### Fixes

- A Redis connection shared by several threads (the cache, session and queue-dashboard stores, used by a multi-threaded server or queue worker) no longer mixes up replies or stalls: every command is one locked round trip (grav-redis 0.2.2). Uses the new releases of grav-redis.

## 0.2.3 (2026-11-27)

### Fixes

- Database connections that the server dropped while idle (MySQL's `wait_timeout`, a restart, a proxy's idle limit) reconnect on their next use instead of failing with "server has gone away" (grav-db 0.2.1). Uses the new releases of grav-orbit.

## 0.2.2 (2026-11-25)

### Dependencies

- Uses grav-orbit 0.3.0 (from their GitHub tags).

## 0.2.1 (2026-11-20)

### Requirements

- Uses the 0.2.1 release of grav-redis.

### Performance

- Numbers, booleans, `null` and strings without escapes are stored and read
  back without building a JSON tree: a memory-store `get` of a number is more
  than twice as fast, and `put` nearly so ([bench/README.md](bench/README.md),
  new). A map is read by walking the parsed object's members instead of
  looking up each key, and `putMany` encodes with a loop instead of a closure.
- `FileCacheStore` names a key's file (its FNV-1a hash in hex) directly
  instead of formatting and padding two halves.

## 0.2.0 (2026-11-20)

### Requirements

- Needs grav 1.9.0 or later, and uses the 0.2.0 releases of the packages it
  depends on.

## 0.1.1 (2026-11-19)

- Uses the newer releases of grav-orbit, grav-db (faster row loading and query building in grav-orbit and grav-db).

## 0.1.0 (2026-11-19)

The first tagged release. Needs grav 1.7.0 or newer.

A cache for [Grav](https://github.com/venomous-maker/grav): `get`/`put`/ `remember` a value under a key, in memory, on a file, [Redis](https://github.com/venomous-maker/grav-redis), or a database table through [Orbit](https://github.com/venomous-maker/grav-orbit) — one of Laravel's Cache facade, in the manner of its array, file, Redis and database drivers — with atomic locks and a rate limiter on top of any store.
