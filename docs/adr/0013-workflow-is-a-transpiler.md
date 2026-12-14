---
status: proposed
---

# WorkFlow is a transpiler, not a run engine

WorkFlow becomes a transpiler for workflow definitions. It parses, validates and
transpiles a definition, then emits it for a target runtime, starting with Ext's
Agenda. It stops running flows: Agenda evaluates runs, and the host executes
operations. The transpiler is written in Rust, builds on Ext's libraries, and ships
only as a shared library with a C interface or as a standalone `workflow`
program.

## Context

WorkFlow's core is a PHP coordination library (ADR 0001). Around it are run
identity and pinned definitions (ADR 0002), deferred completions (ADR 0005),
first-class outputs and input bindings (ADR 0008), diagnostics (ADR 0009),
server-side validation (ADR 0010), ready sets and child runs (ADR 0011), and a
reference queue runtime with claims and an outbox (ADR 0012). Optional adapters
connect Laravel, Temporal, OpenWorkflow (OWS), jq and Illuminate rules. Native
builds through TypePHP, elephc and Manticore are experimental (ADR 0007).

Ext's Agenda (`lib/agenda` in webong/ext) now provides the same run semantics as
a portable C library with a Go binding. It validates a versioned
definition, works out ready steps, resolves inputs, guards steps with `all`,
`any` and `not` conditions whose leaves the host evaluates, and proposes
transactions on Ext's graph store. It covers claims, deferred results, retry
policies, unknown outcomes, cancellation, child runs and recovery after
interruption. Its definition is an ID, a version and ordered steps of kind
`invoke` (a contract operation), `wait` (a named signal) or `child`, linked by
`requires`.

So two implementations of the same run semantics exist, one in PHP and one in C.
Hosts that are not PHP cannot use WorkFlow's runtime without a service
([#3](https://github.com/webong/workflow/issues/3) asks for one for a Go host),
while Agenda already embeds in them.

What only WorkFlow has is the authoring side: a definition format people write,
one validator with stable diagnostics and JSON Pointer paths, an operation
catalog, condition composition, an OWS reader with conformance tests, and
generated client types.

## Decision

### 1. WorkFlow transpiles; it does not run

WorkFlow's job is to turn a definition into one that a runtime executes:

1. **Parse** a source document.
2. **Validate** it with one rule set (ADR 0010), producing the same diagnostics.
3. **Transpile** it into a neutral internal form.
4. **Emit** it for a target, or report why the target cannot express it.

WorkFlow does not keep run state, claim work, deliver callbacks or execute
operations. Those belong to the target runtime and the host.

### 2. Agenda is the first target, not the universal form

The internal form is WorkFlow's own, not Agenda's definition. Agenda is the first
target. Later targets, such as OWS or GitHub Actions, each declare the features
they support. A definition that uses a feature a target cannot preserve fails
with a diagnostic that names the feature and the target. Nothing is silently
dropped or changed in meaning.

For Agenda, the mapping is close:

| WorkFlow | Agenda |
| --- | --- |
| step `id`, `depends_on` | step `id`, `requires` |
| `critical`, `retry_policy`, `input`, `metadata` | the same fields |
| `label`, `retriable` | to be settled by fixtures (Agenda has `name` and `retry_policy`) |
| condition guards (`all`, `any`, `not`, driver leaves) | `metadata.when`, with leaves evaluated by the host |
| deferred completion | a deferred result for the claim |
| child run | a `child` step |

Agenda's `invoke` steps name a contract and an operation, while WorkFlow today
matches a step to an executor through `supports()`. For the Agenda target each
operation step must be bound to a contract operation: either the step names it,
or the transpile request supplies a binding map. An unbound step is an error.

Fixtures prove each row of the mapping before it is relied on. Transpiled Agenda
definitions are checked with Agenda's own `validate` before they are returned.

### 3. Sources

WorkFlow's canonical JSON definition is the first source. OWS is the second; its
current reader, pinned version and conformance kit carry over. The rule from ADR
0006 still holds: an OWS construct outside the supported subset is reported, never
approximated.

### 4. The transpiler is Rust, built on Ext's libraries

The parser, validator, internal form and emitters are written in Rust in this
repository. The transpiler links Ext's Agenda library to validate what it emits.
That needs a Rust binding for Agenda ([webong/ext#320](https://github.com/webong/ext/issues/320))
and static libraries that can be linked into another shared library
([webong/ext#321](https://github.com/webong/ext/issues/321)).
Condition leaves are not evaluated at transpile time; a leaf's syntax (jq, rules or
a custom driver) is checked only for shape, and must be supported by the host
that evaluates it.

### 5. Shipping

A release contains:

- `libworkflow` as a shared library (`.so`, `.dylib`, `.dll`) and a static
  library, with `workflow.h`, `interface.json` and the licenses;
- a standalone `workflow` program with `validate`, `inspect` and `transpile`.

WorkFlow is not published as a Rust crate, and users install no runtime
dependency: Ext's libraries are linked in statically with hidden symbols. The C
interface mirrors Ext's: `workflow_open`, `workflow_call`, `workflow_close` and
`workflow_abi_version`, with JSON requests and results. The `workflow` program
keeps today's exit codes (0 valid, 1 invalid, 2 usage or input error).

### 6. PHP becomes a binding

The PHP authoring API (`FlowDefinition`, `FlowStepDefinition` and conditions)
stays as a thin Composer package that builds the canonical JSON and calls
`libworkflow` through PHP's FFI. Generated Node, Python and Go types keep coming
from one manifest (ADR 0010).

### 7. What leaves WorkFlow

- **The run engine** (`FlowRunner`, `FlowState`, state stores, the queue
  runtime and outbox) is replaced by Agenda. One final PHP release documents how
  to move a host from `FlowRunner` to Agenda.
- **Execution adapters** (Laravel state, Temporal) leave with it. Execution
  belongs to the runtime and the host.
- **The JSON-RPC service and the TypePHP, elephc and Manticore builds** are
  replaced by `libworkflow` and the `workflow` program.
- **The standalone jq library** (`pkg/Jq`) is independent of the engine and can
  continue as its own package.

### 8. WorkFlow and workload stay independent

WorkFlow transpiles definitions; workload runs programs and keeps instances
running. A transpiled step can produce work for workload, but neither depends on
the other. Retries of steps belong to the workflow runtime; restarts of
instances belong to workload.

## Consequences

### Positive

- One implementation of run semantics, Agenda, embeds in any host. #3 is answered
  by transpiling to Agenda rather than by a new PHP service contract.
- Authors keep the validator and diagnostics they have, from every language and
  without PHP installed.
- New targets add an emitter and a feature list, not a runtime.

### Negative

- Existing users of `FlowRunner`, the Laravel adapter, the queue runtime or the
  Temporal adapter must move to Agenda or stay on the last PHP release.
- The validator's rules are rewritten in Rust. The PHP validator stays the
  reference until the Rust transpiler produces the same diagnostics on the same
  fixtures.
- Building needs Cargo and Ext's CMake builds or released libraries.

## Migration

1. Write fixtures: canonical documents and their expected diagnostics, taken from
   the current validator tests, and canonical documents with their expected
   Agenda definitions.
2. Add a PHP emitter for Agenda behind the current validator, to settle the
   mapping and the operation binding on the existing code.
3. Build the Rust parser, validator and Agenda emitter against the fixtures.
4. Ship `libworkflow` and the `workflow` program, and switch the PHP package to
   the binding.
5. Release a final PHP version of the run engine with a migration guide, then
   remove it.
6. Add the OWS reader to the Rust transpiler, with its conformance kit.

## Open questions

- **The binding for operations**: a field on each step, a binding map in the
  transpile request, or both.
- **Targets after Agenda**: OWS output, GitHub Actions, or none for now.
- **The final PHP release**: how long it is supported, and whether the Laravel
  adapter gets a successor that drives Agenda.
- **Input bindings and outputs (ADR 0008)**: whether every binding form maps onto
  Agenda's input resolution, or some need Agenda changes.
- **Definition identity**: how WorkFlow's version and Agenda's pinned digest
  relate when a published definition is transpiled again.
