# ROB-SN — Reactive Operator Behavior · Set Notation

> What is remembered together with what arrived determines what must now be remembered and what must happen next.

**Version 0.1 — consolidated notation reference · 10 December 2026 · RxJS 7.8.2**

ROB-SN is a permanent part of our RxJS Reactive Computation Model. It is not a temporary acronym and is not limited to time operators.

This repository provides a concise, ASCII-first reference connecting the original [RxJS Operator Behavior Set Notation project](https://github.com/hansschenker/rxjs-operator-behavior-set-notation) with our newer RSN, RSM and CSE work. The original project uses the title "RxJS Operator Behavior Set Notation"; our recent RSN discussions use "Reactive Operator Behavior — Set Notation." Both refer to the same modeling approach. The original repository retains the detailed foundation, execution contract, operator analysis templates and implementation roadmap. This new reference does not replace or migrate them.

## 1. The essential notation

~~~text
S x E -> S' x A[]
~~~

Current state and incoming event yield next state and an ordered sequence of actions.

~~~text
Current state + Incoming event
             |
             v
Next state + Ordered actions
~~~

| Symbol | Meaning |
| --- | --- |
| S | Current state (teaching shorthand) |
| E | Incoming event (teaching shorthand) |
| S' | Next state |
| A[] | Ordered finite sequence of actions |
| x | Product / together with |
| -> | Transformation |

**Operator = State Transition + Action Policy**

This is a Mealy-style behavioral model generalized to an ordered finite sequence of actions, including control actions as well as output notifications. Its state space need not be finite.

### Mathematical precision

The teaching expression abbreviates a typed transition function. In the formal version, uppercase names denote spaces, and lowercase names denote their members:

~~~text
delta_p : S x E -> S x A[]
delta_p(s, e) = (s', actions)

s, s' in S
e in E
actions in A[]
~~~

Here p denotes the fixed parameterization. The next state belongs to the same declared state space S; S' in the teaching expression labels the next state, not a different state space.

A[] denotes the space of finite ordered sequences over the action alphabet A, including the empty sequence. The original formal foundation writes this space as the Kleene star of A. We use A[] in the compact RSN-compatible presentation to emphasize the action list rather than an Observable.

The state, event and action spaces are sets of possibilities, but the emitted action sequence is not an unordered set. Order and multiplicity matter:

~~~text
[Cancel(old), Subscribe(new)] != [Subscribe(new), Cancel(old)]
[Emit(a), Emit(a)]            != [Emit(a)]
[]                           != [Emit([])]
~~~

For a complete model, include the initial state, parameterization, transition function, action interpreter/execution contract and valid-state invariants.

## 2. Time-aware ROB-SN

Our RSN temporal extension makes the event occurrence explicit:

~~~text
S x (E @ t) -> S' x A[]
~~~

Read: current state and an event occurring at time t yield the next state and an ordered list of actions.

~~~text
t       point in time on a chosen clock
dt      measured elapsed duration
d       specified duration
Sch     scheduler
e @ t   event e observed at time t
~~~

The formal version can be written:

~~~text
delta_p : S x (E x Time) -> S x A[]
delta_p(s, (e, t)) = (s', actions)
~~~

The event time is an observation, not necessarily a field of the payload. Equal timestamps are possible; event-processing order and synchronous nested execution remain distinct. The timed form extends the original ROB-SN; it does not replace it. A memoryless or synchronous operator may not need an explicit time parameter.

Time originates in sources and clocks/schedulers. The operator uses these to select a temporal policy. A scheduler action can be delayed in real execution, so an intended deadline is not an unconditional wall-clock guarantee.

## 3. RSN versus ROB-SN

| Notation | Responsibility | Perspective |
| --- | --- | --- |
| RSN | Express type, parameter and principal policy | External behavioral view |
| ROB-SN | Specify event-driven transitions and ordered actions | Behavioral state-machine view |

For example:

~~~text
RSN      d (---|!)* (T* -> T*)
ROB-SN   S x (E @ t) -> S' x A[]
~~~

The RSN expression describes debounceTime: select the latest pending value after a specified period of upstream silence. ROB-SN explains how a state-machine model can realize that behavior.

RSN makes the principal behavior visible; ROB-SN refines it into guarded transitions and action rules. ROB-SN is a behavioral model, not necessarily a transcription of the operator's implementation internals.

### The limits of principal policy notation

~~~text
auditTime                 d [--|!]* (T* -> T*)
throttleTime (trailing)   d [--|!]* (T* -> T*)
~~~

These have the same principal RSN-TP expression but different interval-renewal semantics. auditTime waits for another source value to start its next interval. Trailing-only throttleTime starts a new interval after a trailing emission while the source remains active.

With d = 300 ms, ideal scheduler time and an open source:

~~~text
Input                      A @ 0, B @ 100, C @ 400
auditTime                  B @ 300, C @ 700
throttleTime (trailing)     B @ 300, C @ 600
~~~

The detailed state transitions explain the different output times. This trace illustrates the distinction already documented in [RSN Section 14.5](https://github.com/hansschenker/rxjs-rsn#145-distinguish-principal-emission-policy-from-complete-semantics). Identical principal policy expressions do not guarantee equivalent implementations.

## 4. The five-slot view

The original ROB-SN project defines five complementary slots:

| Slot | Question |
| --- | --- |
| Event | What arrived? |
| Memory | What must be remembered? |
| Lifecycle | What is connected, owned or being released? |
| Execution status | Is this execution open, or how did it end? |
| Next actions | What must happen next, and in which order? |

Persistent state can be decomposed into status, lifecycle bookkeeping and processing memory. Events and action sequences are not automatically persistent-state fields.

A memoryless processing core has one possible state, not an empty state space. State is scoped to a connection unless an explicit sharing policy changes its ownership.

## 5. Worked example — debounceTime

~~~text
Parameter   d
Type        T* -> T*
Policy      (---|!)*
RSN         d (---|!)* (T* -> T*)
~~~

A conceptual state space has three modes: Idle, Pending(value, deadline) and Closed. A pending deadline is updated on each arrival; timer identities or equivalent guards prevent obsolete work from releasing a superseded value.

~~~text
State:    Idle | Pending(a, deadline) | Closed
Event:    Next(a) | TimerCheck | Complete | Error(e) | Unsubscribe
Actions:  Emit(a), Schedule(deadline), CancelTimer,
          CompleteDownstream, Fail(e), DisposeOwned
~~~

The following is a macrostep policy sketch, not an implementation-faithful microstep model:

| State / event | Next state | Action policy |
| --- | --- | --- |
| Idle, next(a) at t | Pending(a, t+d) | Remember value and arrange deadline |
| Pending, next(b) at t | Pending(b, t+d) | Replace pending value and move deadline |
| Pending, scheduled check before deadline | Pending | Wait until updated deadline |
| Pending, valid scheduled check at/after deadline | Idle | Emit pending value and clear scheduled work |
| Pending, source completes | Closed | Flush pending value, complete, release owned work |
| Idle, source completes | Closed | Complete and release owned work |
| Active, source errors | Closed | Discard pending value, propagate error, release owned work |
| Active, unsubscribe | Closed | Cancel scheduled work and discard pending value; no downstream completion |
| Closed, any late event | Closed | No new downstream notification |

The time check must refer to the current pending value's deadline, not a superseded one. RxJS 7.8.2 can reuse a scheduled action and reschedule it after the deadline moves; the model does not require a new timer allocation on every arrival.

~~~text
d = 300ms

Input:   A @ 0, B @ 100, C @ 200, D @ 700
Output:  C @ 500, D @ 1000
~~~

Source remains open; scheduler time is idealized. Completion, errors and cancellation change the trace as specified above.

### Execution contract

The compact transition equation does not by itself guarantee correct execution order. RxJS can synchronously reenter during emission, subscription, user functions and teardown. An action list is ordered, not atomic. A logical Closed post-state must not be interpreted as closing the destination before a required preceding emission. Full models must expose intermediate writes, ownership, cancellation and nested execution wherever observable.

Unsubscription is not a fourth downstream notification. It closes a connection; whether underlying external work stops depends on the source's teardown contract. These distinctions are explained in the original [Execution Contract](https://github.com/hansschenker/rxjs-operator-behavior-set-notation/blob/main/docs/EXECUTION-CONTRACT.md).

## 6. Our complementary notation layers

~~~text
Type Algebra       T* -> R*
Policy Algebra     [!|--|!]*
RSN                d [!|--|!]* (T* -> T*)
ROB-SN             S x (E @ t) -> S' x A[]
~~~

ASCII is canonical. Use fenced Markdown text blocks to preserve every symbol, especially the vertical bar in policy expressions. Markdown escaping belongs to the presentation layer, not the notation.

## 7. ROB-SN in CSE

The following is a conceptual refinement and verification path, not a claim that these integrations are already implemented:

~~~text
RIL        Express reactive intention
  |
RIM        Represent reactive intention
  |
RSM        Identify candidate reactive policies
  |
RSN        Express principal behavior
  |
ROB-SN     Specify state transitions and action policies
  |
Verify     Check traces, lifecycle and invariants
  |
RxJS       Realize the verified specification
~~~

CSE may use pre-existing validated operator models rather than regenerate a state-machine specification for every workflow. The model and implementation must be checked for the required equivalence under declared assumptions.

| Project | Responsibility |
| --- | --- |
| [rxjs-ril](https://github.com/hansschenker/rxjs-ril) | Reactive Intention Language |
| [rxjs-rim](https://github.com/hansschenker/rxjs-rim) | Reactive Intention Model |
| [rxjs-rsm](https://github.com/hansschenker/rxjs-rsm) | Integrated semantic matrix |
| [rxjs-rsn](https://github.com/hansschenker/rxjs-rsn) | Succinct type and policy notation |
| [rxjs-tof](https://github.com/hansschenker/rxjs-tof) | Operator policy inventory |
| [rob-sn](https://github.com/hansschenker/rob-sn) | Concise ROB-SN reference |
| [rxjs-operator-behavior-set-notation](https://github.com/hansschenker/rxjs-operator-behavior-set-notation) | Detailed original ROB-SN foundation |
| [rxjs-operator-mealy-tuples](https://github.com/hansschenker/rxjs-operator-mealy-tuples) | Mealy-style formal descriptions |
| [rxjs-ops](https://github.com/hansschenker/rxjs-ops) | Operator semantic knowledge |
| [rxjs-ltl](https://github.com/hansschenker/rxjs-ltl) | Temporal obligations |
| [rxjs-rag](https://github.com/hansschenker/rxjs-rag) | Knowledge retrieval |
| [rxjs-cse](https://github.com/hansschenker/rxjs-cse) | Construction Engine |
| [rxjs-cse-plan](https://github.com/hansschenker/rxjs-cse-plan) | Architecture and planning |

## 8. Model, observe, classify, verify

Use the established Model -> Observe -> Classify workflow from the original ROB-SN project, with Intuition -> Specification -> Verification as the teaching progression.

1. Identify the scoped operator, parameterization, input events and intended behavior.
2. Describe the external type and principal policy in RSN.
3. Define state, initial state, event space and action alphabet.
4. Specify guarded transitions and the execution contract.
5. Derive behavioral qualities and compare with pinned source and traces.
6. Check invariants, including no notification after terminal delivery, resource ownership, cancellation, equal-time ordering and synchronous reentrancy.
7. Classify the behavior and record the evidence in the operator knowledge model.

The present document is a teaching and specification reference. Its examples are conceptual, version-pinned descriptions, not executable tests or formal proofs. No runtime test suite has been added or run in this repository.

## References and provenance

- [Original ROB-SN README](https://github.com/hansschenker/rxjs-operator-behavior-set-notation/blob/main/README.md) — source blob fe67471f2d3d900cc3a48cd84dc4aec8404cb0b6.
- [Set-theoretic foundation](https://github.com/hansschenker/rxjs-operator-behavior-set-notation/blob/main/docs/FOUNDATION.md) — source blob 355d8cd77c3e7a413e15268b0b4d425d349a652e.
- [Execution contract](https://github.com/hansschenker/rxjs-operator-behavior-set-notation/blob/main/docs/EXECUTION-CONTRACT.md) — source blob 295cc74180c14a56b0a614b2be4d5fa0341651f4.
- [RSN Section 10](https://github.com/hansschenker/rxjs-rsn#10-reactive-operator-behavior) and [RSN Temporal Policy Notation](https://github.com/hansschenker/rxjs-rsn#14-rsn-temporal-policy-notation-rsn-tp) — source README blob c11165d96f6bfed6b9a74ff36cc523616df8716a.
- RxJS 7.8.2: [debounceTime](https://github.com/ReactiveX/rxjs/blob/7.8.2/src/internal/operators/debounceTime.ts), [audit](https://github.com/ReactiveX/rxjs/blob/7.8.2/src/internal/operators/audit.ts), [throttle](https://github.com/ReactiveX/rxjs/blob/7.8.2/src/internal/operators/throttle.ts).

## Authors and acknowledgement

Hans Schenker — concept, direction and RxJS teaching research.

ChatGPT (OpenAI, GPT-6.2) — co-author and main contributor to this consolidation and exposition.

---

**RSN describes the reactive behavior we want.**

**ROB-SN specifies how that behavior unfolds.**

**CSE constructs reactive computations from intentions and verified knowledge.**
