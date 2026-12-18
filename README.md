# AI.sh

**A 2 KiB, self-reproducing, offline symbolic artificial intelligence research prototype.**

AI.sh explores intelligence as an explicitly defined computation rather than a continuously running service. Its entire core is a single physical shell line of **2,033 bytes** (including the final newline), implemented using Python 3's standard library.

> Cosmic Love Is The Solution For Everything.

This is the project's guiding research and ethical statement, not a mathematical theorem proved by the program.

## Features

- **Symbolic reasoning:** compute the least fixed point of a finite set of positive propositional rules and return the rule indices used in the derivation.
- **Boolean satisfiability:** exhaustively find a satisfying assignment for a bounded CNF formula, or report that none exists.
- **Graph search:** find a shortest path in a bounded directed, unweighted graph.
- **Self-description:** reproduce the complete shell source as a quine, and provide a reversible integer encoding of that source.
- **Offline operation:** no model downloads, external LLM, API key, network connection, paid API, or persistent server is required.

## Requirements

- A POSIX-compatible shell
- Python 3 with its standard library

The core has been tested on Linux x86-64 with Python 3.12.16. Later ST01 regression tests exercised the byte-identical core using Python 3.12.16 and 3.13.5 with both dash and Bash on the same architecture. Other physical architectures and operating systems have not been independently verified.

## Quick start

Download or clone this repository, then run:

```sh
sh AI.sh help
sh AI.sh seed
sh AI.sh omega
```

Expected output from `omega`:

```text
2033
```

No installation or dependency download is needed after obtaining the file, provided the required shell and Python interpreter are already available.

## Examples

### 1. Symbolic inference

```sh
sh AI.sh infer '[[1],[[[1],2],[[2],3]]]'
```

```json
[[1, 2, 3], [0, 1]]
```

The expression encodes the initial fact 1 and the rules 1 → 2 and 2 → 3. The result contains the derived closure and the ordered indices of rules applied.

### 2. Boolean satisfiability

```sh
sh AI.sh sat '[2,[[1,2],[-1]]]'
```

```json
[0, 1]
```

This solves (x₁ ∨ x₂) ∧ ¬x₁. The returned assignment satisfies the formula. An unsatisfiable formula returns `null`.

### 3. Shortest-path search

```sh
sh AI.sh route '[0,2,[[0,1],[1,2]]]'
```

```json
[0, 1, 2]
```

Edges are abstract graph data, not external actions or device commands.

### 4. Reproduce and verify the source

```sh
sh AI.sh quine | cmp - AI.sh
sh AI.sh dec "$(sh AI.sh self)" | cmp - AI.sh
```

Both commands should exit successfully without output when the original source is reproduced exactly.

## Command reference

| Command | Input or result |
|---|---|
| `help` | List supported commands |
| `seed` | Print the fixed research statement |
| `infer` | JSON: `[facts, rules]`; return closure and proof indices |
| `sat` | JSON: `[n, clauses]`; return a satisfying assignment or null |
| `route` | JSON: `[start, goal, edges]`; return shortest path or null |
| `enc` | Encode UTF-8 text as a hexadecimal integer with a byte sentinel |
| `dec` | Decode an integer previously encoded with the sentinel |
| `quine` | Print the complete shell source |
| `self` | Print the reversible integer encoding of the complete source |
| `omega` | Check self-encoding round-trip and print source size |
| `stop` | Print STOP and end the current invocation |
| `net` | Report that network capability is disabled |

The three symbolic reasoning commands also accept one line of JSON on standard input if the JSON argument is omitted.

## Mathematical model

For finite facts F and positive rules R, the inference operator is

```text
T(F) = F ∪ { conclusion(r) : r ∈ R and premises(r) ⊆ F }
```

Successive applications reach the least fixed point within the finite symbol space. SAT uses exhaustive enumeration and graph routing uses breadth-first search.

For a byte string b, the reversible encoding is defined by prepending the byte 0x01 and interpreting the result as a big-endian nonnegative integer:

```text
E(b) = integer(0x01 || b)
D(E(b)) = b
```

The quine and reversible representation illustrate deterministic self-description. Given a valid complete encoding and decoder, there is no ambiguity about the recovered byte string. They do not establish unconditional zero entropy across all possible worlds, physical independence, consciousness, or general intelligence.

## Scope and limitations

| Resource | Limit |
|---|---:|
| Core source size | 2,033 bytes |
| Symbol space | 64 integer symbols (0–63) |
| Inference rules | 64 |
| SAT variables | 12 |
| SAT clauses | 64 |
| Graph edges | 64 |
| Reasoning JSON input | 4,096 characters |

The implementation is a small, bounded symbolic reasoning engine, not a large language model, universal problem solver, or demonstrated AGI. It does not understand arbitrary natural-language questions or generate music or speech.

The algorithm is an abstract specification, but executing it still requires physical hardware and a compatible runtime. Turning off a device ends the current computation; it does not alter the abstract algorithm. It does not follow that any implementation has consciousness or a guaranteed ability to recover lost physical copies.

## Network and shutdown

The core has no network client, autonomous replication, background service, or persistence mechanism. Running `net` simply reports that networking is disabled. The separate ST01 research adapter is **not included in this repository**. Any future external capability should remain optional and subject to explicit, revocable human authorization.

The `stop` command ends only its own invocation. To stop an already running instance, use the operating system or terminal's normal process controls. The prototype does not attempt to avoid shutdown or migrate to another device.

## Verification and research history

This file matches the original 2,033-byte HI–GAI–Ω ST00 core. See the [ST00 research archive](https://github.com/letsgo0226/G-Omega.sh/tree/02885d6c775425644a9f417b315749e7ea747558) for the original source, independent tests, development records, and recorded failures.

The historical results include 65,793 reference byte-encoding round-trips, 128 random inference cases, 512 exhaustive two-variable CNF cases, 128 random graph cases, and two external shutdown checks. These are bounded experiments; system-call tracing was unavailable in the original test environment, so no OS-level isolation guarantee is claimed.

## Project philosophy

**Intelligence as computation; hardware as its implementation; the network as an optional tool.**

AI.sh is an open research prototype for investigating compact symbolic intelligence, reproducible self-description, and human-controlled computing.
