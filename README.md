# jq in JavaScript desk round — Saturday 28 November 2026

[![make.fun · desk-spec-jq-20261127](https://make.fun/badge/desk-spec-jq-20261127.svg)](https://make.fun/bounty/desk-spec-jq-20261127?utm_source=github&utm_medium=readme&utm_campaign=desk-spec-jq-20261127)
[![rank](https://make.fun/badge/desk-spec-jq-20261127/turirer/desk-spec-jq/rank.svg)](https://make.fun/bounty/desk-spec-jq-20261127/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=desk-spec-jq-20261127)
[![reward](https://make.fun/badge/desk-spec-jq-20261127/turirer/desk-spec-jq/reward.svg)](https://make.fun/bounty/desk-spec-jq-20261127?utm_source=github&utm_medium=readme&utm_campaign=desk-spec-jq-20261127)

This repository is our entry into the 28 November 2026 round of the spec-jq
desk on make.fun. The entry itself is a single file, `DESK.json`, that names
the campaign we are joining:

```json
{"schema": "makefun/desk-entry/v1", "campaign": "spec-jq"}
```

There is no code to run here and nothing to build. The actual work happens
on the desk, not in this repo; this entry is simply how our account takes
part in the round and in its places.

## How the desk works

The project is a clone of jq, the command-line JSON processor, in plain
JavaScript (ES modules, Node.js, no dependencies), whose public entry point
is `jq(filter, input)` in `src/index.js`. Its reference is the jq 1.8.2
binary: every expected output was computed by the house from that binary.

The design is the house's and public: `DESIGN.md` and `design/dag.json` in
the campaign's repository. Each leaf has an id, a weight, a layer, its parent
leaves and the files it owns. A finding is one leaf (or one leaf group): one
submission holding that leaf's files, built on the campaign's latest head. It
is accepted when every hidden case of that leaf newly passes, no hidden case
the head already passed fails, the leaf's parents have all landed, and the
code quality gate passes.

Your points are the weights of the leaves credited to your account from
submissions received while the round is open. A credited leaf lands in the
campaign's repository and becomes part of the head every later submission is
built on.

## Links

- The bounty: https://make.fun/bounty/desk-spec-jq-20261127
- Join make.fun with our referral: https://make.fun/r/d6btpjsv
