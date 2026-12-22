# kerix

Lockfile drift checker: kerix verifies that your package lock still agrees with the manifest and that nothing slipped in unannounced.

## Why a separate checker

Package managers repair lockfiles for you, often without saying so. That is convenient at your desk and hazardous in review, where a two line manifest change arrives with 4,000 lines of lock churn that nobody reads. Buried in there can be a tarball fetched from a different host, or a hash that changed while the version number stayed put.

## Supported formats

`package-lock.json` versions 2 and 3, `Cargo.lock`, `poetry.lock` and `go.sum`. The format is recognised from the content, so renamed copies work.

## Commands

```sh
kerix check                       # manifest and lock agree
kerix compare main.lock HEAD.lock # what really moved
kerix origins                     # list every download host
```

A comparison groups changes by risk:

```
ALERT   left-trim 1.3.0      integrity hash changed, version unchanged
ALERT   colour-kit 2.1.4     resolved host is now mirror.example.net
NEW     tiny-queue 0.9.0     pulled in by job-runner 5.0.0
BUMP    yaml 2.3.1 -> 2.4.0  direct dependency
quiet   212 entries only reordered
```

## Install

kerix is a Python package without dependencies of its own, which seemed only proper for this job.

```sh
pip install --no-deps ./kerix
```

## In code review

Add a step that runs on any change to a lock:

```sh
git show origin/main:package-lock.json > /tmp/base.lock
kerix compare /tmp/base.lock package-lock.json --fail-on alert
```

The job fails for changed hashes and new hosts and stays green for ordinary upgrades. When an alert is legitimate, for instance after moving to an internal registry, record it in `.kerix-allow` as `host mirror.example.net` so the reason is visible in history.

## What counts as agreement

Every direct dependency in the manifest must have a locked version that satisfies its range. Entries no manifest asks for, directly or through another package, are reported as orphans; they are usually leftovers from a merge resolved by hand. Peer and optional dependencies are treated according to the ecosystem's own rules, so a platform specific binary that is absent on Linux is not an error.

## Offline by design

kerix never contacts a registry. It compares the files you give it, which means it can tell you a hash changed but not which of the two is correct. To settle that, download the artifact and hash it yourself, or clear your cache and regenerate the lock on a machine you trust.

## Exit codes

| Code | Meaning |
|---|---|
| 0 | in agreement |
| 1 | drift or alerts |
| 2 | a file could not be understood |

## Not covered

It does not scan for known vulnerabilities or judge licences. Plenty of tools do those well and need a database to do it, which this one deliberately avoids.

## A worked alert

Suppose the first row of the sample appears on a branch that only meant to add a queue library. Start by looking at history for that entry, since a publisher cannot normally replace a released archive on the public registries. A new hash under an old number usually means the lock was regenerated against a private mirror that repacks files, or that someone edited the text by hand during a conflict. Either way, find out before merging.
