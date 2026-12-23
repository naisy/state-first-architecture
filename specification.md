# State-First Architecture (SFA) Technical Specification

## 1. Purpose and Scope

This document is the normative specification that defines the common concepts and execution semantics of State-First Architecture (SFA).

SFA is a design approach that models system flow control as explicit `State`, `Event`, `Context`, `Transition`, `Guard`, `Action`, and `Role` boundaries, and does not allow hidden control logic outside the state transition model.

This document specifies:

- the components of a State machine
- the rules for applying Events to Transitions
- the execution order of a Transition
- termination conditions for AUTO transitions
- Projection from external input to Canonical Events
- Role boundaries and runtime ownership
- Event outcomes and failure handling
- common principles for the State machine lifecycle
- the scope of static and runtime verification

This document does not prescribe application-specific screens, key bindings, persistence formats, communication protocols, game rules, or business rules. Those belong to the domain specification of each system that uses SFA.

### 1.1 Normative Terms

The key words in this document are to be interpreted as follows:

- **MUST**: required for SFA conformance
- **MUST NOT**: prohibited for SFA conformance
- **SHOULD**: recommended; deviation is permitted only when there is a reasonable justification
- **MAY**: optional

---

## 2. Core Principles of SFA

### 2.1 Explicit State

State that affects control decisions MUST be represented explicitly as State or Context.

Booleans, sequence values, timeout waits, ownership, pending status, and similar control information MUST NOT be retained as implicit variables that cannot be observed from the state transition model.

Local calculations, temporary variables, and rendering-only values do not all need to become State. SFA concerns control state that affects system flow, acceptable Events, exclusivity, ownership, retries, and completion decisions.

The behavior required by the domain specification determines which input histories the automaton must distinguish (Section 3.1.1).

### 2.2 Canonical Event

Events accepted by a State machine MUST be defined as Canonical Events independent of the original input source.

Raw input such as keyboard input, HTTP responses, messages, timers, Worker notifications, and AI decisions is converted into Canonical Events through Projection.

### 2.3 Declared Transition

State changes MUST occur through declared Transitions.

A Role, UI, Worker, Controller, or Action MUST NOT bypass the defined flow by directly jumping across control States without a Transition.

### 2.4 Pure Guard / Controlled Action

A Guard evaluates whether a Transition may be applied using the current State, Event, and explicit Context as input. A Guard MUST NOT modify Context.

An Action is responsible for Context changes or external side effects associated with a selected Transition. The scope that an Action may modify MUST be explicit.

### 2.5 Explicit Role and Ownership

Every State MUST identify the Role that owns it.

For a process spanning multiple steps, or a process in which multiple control actors compete, runtime ownership, preemption rules, completion conditions, invalidation conditions, and release conditions MUST be explicit.

### 2.6 Observable Outcome

The result of Event handling MUST be observable. An implementation SHOULD distinguish application, discard, rejection, unhandled input, and failure rather than representing all of them as “nothing happened.”

---

## 3. Core Metamodel

### 3.1 State Machine Instance

A State machine instance contains at least the following:

```text
MachineInstance = {
  current_state,
  context,
  definition,
  role,
  lifecycle_identity
}
```

- `current_state`: the current State ID
- `context`: explicit data read by Guards and updated by Actions
- `definition`: State and Transition definitions
- `role`: the owner of the instance or current State
- `lifecycle_identity`: an ID or equivalent boundary that identifies the instance

#### 3.1.1 Automaton Resolution and Distinguishable Histories

An SFA State machine can be viewed as an automaton that updates its state and produces outcomes and effects in response to inputs. Its control state at a given point includes the State ID and the explicit Context used in subsequent decisions. **Resolution** here means the ability to keep the distinctions required by the specification available until they are needed.

**If the domain specification requires different behavior when the same input sequence follows two reachable input histories, the model MUST preserve the distinction in a form available to the decision that depends on it.** This includes cases where the next input produces the same result and the difference first appears several inputs later.

Identify the boundary at which inputs are supplied and the boundary at which results are observed. Start both histories under the same initial conditions, then apply the same continuation under the same external conditions. Include timing and ordering in the comparison when they affect a decision. Compare the observations required by the domain specification. These may include input acceptance, Event outcomes, which external effects occur, their targets, and their count, order, and timing.

The model MAY represent a distinction using separate States, Context within a State, or an Event that conveys a distinction made by a declared input producer. When the producer makes a decision based on history, Section 2.1 applies to the state used in that decision. Section 3.4.1 governs the provenance of decision inputs. A value that becomes available only after the decision cannot satisfy this requirement.

For example, if the previous input value suffices, the model need only retain that value. SFA does not require the full history, a State ID per history, or minimization of the automaton. Section 15.1 illustrates this principle.

This section addresses which distinctions the model must preserve. Section 3.6 covers how the retained information determines each Guard's truth value. Section 4.2 covers candidate selection.

### 3.2 State Definition

A State definition MUST contain at least the following:

```json
{
  "state_id": "FE_IDLE",
  "role": "frontend",
  "description": "A stable state that can accept input",
  "on_enter": null,
  "on_exit": null,
  "next_transitions": []
}
```

`on_enter` and `on_exit` are optional. When used, their execution order and failure behavior MUST follow Section 4.3.

### 3.3 Transition Definition

A Transition contains at least the following:

```json
{
  "event": "SUBMIT",
  "guard": "can_submit",
  "action": "start_submission",
  "target_state": "FE_WAITING_BE",
  "outcome_policy": "REJECT_IF_GUARD_FALSE"
}
```

- `event`: the target Canonical Event
- `guard`: a pure function that evaluates whether the Transition may be applied; when omitted, it is treated as always valid
- `action`: an optional function that changes Context or performs a side effect
- `target_state`: the destination State
- `outcome_policy`: the Event outcome policy when the Transition is not applicable. This field is optional on each Transition but SHOULD be explicit. Step 5 of Section 4.2 governs how to determine the policy when no candidate is selected.

For example, if a candidate specifies `REJECT_IF_GUARD_FALSE` and its Guard is false, evaluation continues with the next candidate, if any. The outcome policy applies at step 5 of Section 4.2 when no candidate is selected.

### 3.4 Context

Context is not merely an unstructured data store. Values used for control decisions SHOULD define their name, meaning, owning Role, lifecycle, and restoration policy.

Invariants for entity identity, version, sequence, checkpoint, and similar data MAY be specified as contracts separate from the State machine definition.

#### 3.4.1 Provenance

For every Context item used in a control decision, the implementation MUST declare **how the value was produced (its provenance)**.

A provenance declaration contains at least:

- **origin**: the kind of source (observation, a decision made by another machine, external input, derived computation, or configuration)
- **producer**: the place that actually produces the value (a function, module, machine, or external boundary)
- **freshness**: the point in time the value represents (determined within the same Transition, the most recent observation, refreshed periodically, or fixed at startup)

Context items that carry the same meaning MUST NOT be computed independently in two or more places. When several consumers need the value, the value produced by the single declared producer is passed to them.

A Guard MUST be pure (Section 2.4), but **purity does not imply correctness**. If the value handed to a Guard is produced incorrectly, the decision is wrong even when the predicate is right. Provenance therefore MUST be treated with the same rigor as the Guard predicate itself.

Guard, Action, and Projection implementations MUST NOT produce a Context item through any path other than its declared producer. When an implementation turns out to need a newly derived value for a decision, the Context item and its provenance are added to the definition first.

> Incorrect decisions appear more often in how the value handed to a predicate was produced than in the predicate itself. Declaring provenance makes that production path verifiable, and structurally forbids computing the same value twice — the situation in which only one of the two copies gets corrected.

### 3.5 Scope of the Definition Set as the SSOT

In SFA, the trusted specification source is not the State JSON alone. It is an internally consistent definition set containing at least:

- State catalog
- Event catalog
- Transition definitions
- Guard registry and contracts
- Action registry and contracts
- Projection policy
- Role and ownership policy
- Lifecycle policy
- Invariant definitions
- Contract tests or equivalent verification assets

Even when some of these elements are implemented directly in code, they MUST be mutually traceable.

### 3.6 Guard Contract and Validity Range

#### 3.6.1 Requirements for All Guards

For each Guard, the definition set (Section 3.5) MUST specify the following so that each permitted combination of inputs determines exactly one truth value.

- The State, Event, and Context fields used, with each value's type, domain, producer, and observation point (Section 3.4.1).
- The necessary and sufficient condition for the Guard to be true. Specify whether boundary values are included, along with units, rounding rules, and type conversions wherever they affect the result.
- How and where to handle missing inputs, out-of-range values, acquisition failures, or inconclusive approximations if any can occur. If the system handles such a case as a separate Event before Guard evaluation, reference that rule.

A definition MAY use an expression, a decision table, or a precisely defined pure function to specify the condition. A description that permits different truth values for the same definition and inputs fails this requirement. Section 15.2 illustrates a boundary case.

#### 3.6.2 Additional Requirements for Guards with Approximations

When a Guard contains an **approximation**, that approximation MUST be declared.

An approximation is any means of reaching a decision with finite resources by examining only part of the subject, or by representing the subject with a simplified model. Examples include a bounded lookahead depth, sampling, reuse of a cached value, a search with an upper bound, and aggregation into a single representative value.

An approximation declaration contains at least:

- **approximated**: what was approximated (the subject that should be examined, and the part actually examined)
- **valid_when**: the condition under which the approximation is sound
- **breaks_when**: the condition under which the approximation fails; this MUST be written **as a property of the subject**, not as a likelihood
- **on_break**: what happens when it fails (admits incorrectly, refuses incorrectly, or cannot decide)

A Guard whose approximation fails toward **admitting incorrectly** MUST NOT be used for a safety-related decision. For safety-related decisions, an approximation MUST be designed to fail toward **refusing incorrectly**.

The condition declared in `breaks_when` MUST actually be exercised as a negative control during verification (Section 11.3).

> The judgment "this range is sufficient for the purpose of the decision" is itself capable of being wrong. If the approximation is not declared, that judgment is never reviewed by anyone. Once the breaking condition is written as a property of the subject, whether that condition actually holds can be checked against the subject's real data.

### 3.7 Responsibility Boundaries (Judgements Not Owned)

The responsibility of a State machine is not determined by enumerating **what it owns** alone. When it is part of the design that a given judgement is **not made by that machine**, that fact reaches the next implementer only if the definition states it.

In a system where judgements are divided across several machines, the implementation SHOULD declare **the judgements that machine MUST NOT make** and **where each of those judgements is made**.

The declaration contains at least:

- **judgement**: the judgement that must not be made here (what is not decided)
- **owned_by**: the machine that makes it, and the identifier of the invariant that grounds it
- **rationale**: why it must not be made here

When the same judgement is made in two or more places, **the definition no longer determines which one is authoritative**. Role ownership (Section 7) governs the ownership of State and does not express "the judgement this machine must not make". The two are separate declarations.

A declaration of judgements not owned SHOULD be written in a form that can be checked statically: that the implementation of that machine does not reference the predicates or inputs corresponding to the declared judgement.

> A judgement will be placed wherever there is a place to put it. The incentive — "it would be quicker to count it here", "it would be quicker to decide it here" — arises on every implementation. Declaring what is not owned gives the definition an answer to that incentive. Without the declaration, the same rule is copied into several places and diverges over time.

### 3.8 Definition Gaps

A **definition gap** is a point where a missing requirement, design decision, or part of the state machine definition prevents the definition set from determining a required behavior within scope. A model under development MAY record known behavior alongside definition gaps.

#### 3.8.1 Content and Location

A recorded gap MUST identify the affected subject and location, what is known, what is missing, and the basis for this assessment. Locate the gap as precisely as the available information permits, for example at a State, an Event, or a particular candidate's Guard or Action. Leave an unknown successor unspecified. The following categories help identify what remains to be decided.

| Category | Missing information |
| --- | --- |
| Specification | What behavior is required and under which conditions |
| Design | How to achieve a known result, including which information to retain, when to retain it, and which operations to perform |
| Automaton | How the definition set represents a known distinction, condition, operation, or transition in the agreed design |

Lack of investigation, implementation, or verification alone does not establish a definition gap. An explicit decision to do nothing or discard an input is defined behavior.

#### 3.8.2 Diagrams and Execution

A diagram SHOULD mark a gap at its location, describe the missing information, and distinguish its links to known elements from executable Transitions, for example with dashed lines. End the depiction at the gap if the successor is unknown. Preserve known branches and mark only the affected branches.

For example, an application has known startup and termination boundaries, but what it should do after startup is undecided.

```text
Startup - - > [Definition gap · Specification · What happens after startup?] - - > Termination
```

The dashed links show the extent of current knowledge. The diagram implies neither immediate termination nor eventual termination along every path. If termination itself is uncertain, omit the second link and the termination label.

A tool MUST NOT treat a gap marker or its explanatory links as executable States, Transitions, or Event outcomes. A generator or execution engine MUST NOT invent behavior that depends on a gap or connect the surrounding elements directly to bypass it. It MUST identify the gap and the dependent scope. For that scope, it MUST NOT report that code generation or loading for execution succeeded. Checks and generation for independently defined scopes MAY continue.

#### 3.8.3 Resolution

Before marking a gap as resolved, the reviewer MUST confirm that the definition set determines the affected decision and result or that a scope change made the decision unnecessary. If only part of the gap is resolved, identify the remaining gap at its location. Implementation and verification are assessed separately.

---

## 4. Engine Execution Semantics

### 4.1 Event Acceptance

The SFA engine applies a Canonical Event to the current MachineInstance.

An Event SHOULD contain at least the following information:

```text
Event = {
  type,
  payload,
  source_role,
  correlation_id?,
  metadata?
}
```

A `correlation_id` or timestamp MAY be used for domain requirements or observability. However, the basic decision about whether an Event is acceptable in the current State MUST NOT depend only on hidden chronological comparisons.

### 4.2 Ordered Transition Evaluation

When multiple Transitions exist for the same Event, they are evaluated in declaration order as priority order.

During one candidate selection for one Event, all candidates MUST use the same State, Event, and Context values. For changing inputs such as a clock reading, use the value at the declared observation point. Candidates MUST NOT use different values obtained by taking fresh readings. This rule does not require copying the entire Context.

1. Obtain, in declaration order, all Transitions in `current_state` whose Event matches `event.type`.
2. Evaluate each Guard in order.
3. Select the first candidate whose Guard succeeds.
4. Once a candidate is selected, stop evaluating later candidates for selection. Section 4.2.1 governs observation of co-satisfiable candidates.
5. If no candidate succeeds, return `DISCARDED`, `REJECTED`, or `UNHANDLED` according to the outcome policy.

For step 5, the definition set (Section 3.5) MUST identify a policy that determines a unique outcome both when there are no candidates and when all candidates fail their Guards. If multiple policies apply, their precedence or a resolution rule MUST be explicit. Section 7.3 applies when an Event is identified as delayed and the current State has no corresponding Transition.

For example, suppose candidate A specifies rejection on Guard failure and candidate B specifies discard. If both Guards fail, the selection order in steps 1–4 alone does not determine the outcome. A shared rule MAY specify which policy applies when both Guards fail.

Because Guard evaluation order is semantically significant, reordering definitions MUST be treated as a behavioral change.

#### 4.2.1 Co-Satisfiable Candidates

The engine has already evaluated every candidate preceding the selected one, and each failed its Guard. Because step 4 ends evaluation for selection, the selection result alone generally does not reveal which later candidates also held.

When multiple candidates for the same Event can hold at once, those candidates MUST declare that they are co-satisfiable.

The declaration contains at least:

- **co_satisfiable_with**: the identifiers of the other candidates that can hold at the same time
- **why_one_is_chosen**: why selecting a single candidate is nevertheless correct (identical effect, a precedence fixed by the domain, and so on)
- **must_record**: those unselected candidates whose having held MUST be recorded

For declared candidates, the engine or the Action MUST be able to retain **the set of candidates that held** in the outcome (Sections 6.3 and 12).

The record of co-satisfaction MUST use the State, Event, and Context values in effect at selection. To determine the set, the engine or the Action MAY reuse existing Guard results and, where necessary, evaluate the pure Guards of later candidates for observation. This observation MUST NOT change the selection or execute the Action of any unselected candidate.

For example, suppose candidates A, B, and C for the same Event have Guards `x < 0`, `x > 0`, and `x >= 2` in declaration order, and B and C are declared co-satisfiable. When `x` is 1 or 2 at selection, A fails and B is selected. The set is `{B}` for 1 and `{B, C}` for 2. If B's Action resets `x` to 0, the set remains unchanged.

Multiple triggers with the same effect MUST NOT be recorded under the name of the first matching candidate alone. When the record collapses to one, later analysis cannot distinguish "the other trigger did not hold" from "the other trigger held but was not recorded".

> This gap is not a coding habit; it is a consequence of ordered evaluation. The specification elsewhere requires a **forensic minimum** (Section 10.2). Declaration and recording are required so that the execution semantics do not create a state that the specification demands be traceable. Where candidates cannot hold at once, no declaration is needed and this subsection imposes nothing.

### 4.3 Transition Execution Order

The standard execution order is:

1. finalize the selected Transition
2. execute the source State's `on_exit`
3. execute the Transition Action
4. update `current_state` to the target State
5. execute the target State's `on_enter`
6. record the `APPLIED` outcome
7. evaluate AUTO Transitions in the target State

If an implementation uses a different order, it MUST document that order and fix it with contract tests.

### 4.4 Action Failure and Atomicity

When an Action fails, a partially applied State or Context change MUST NOT be treated as successful.

The implementation MUST explicitly use one of the following approaches:

- **Atomic rollback**: restore Context and State to their pre-Transition values and return `FAILED`
- **Failure transition**: record the failure in Context and move to a declared failure State
- **Compensating action**: perform a compensating Action and then move to a failure State

When an external side effect cannot be fully rolled back, that fact and the retry policy MUST be explicit.

#### 4.4.1 External Side-Effect Reconciliation

An external Action may have an **ambiguous outcome**: the external side effect may already have occurred even though the caller did not receive or retain confirmation of it. A timeout, lost response, process crash, transport interruption, or equivalent loss of observation MUST NOT by itself be treated as evidence that the side effect did not occur.

When an Action can cause an external side effect and the implementation can lose certainty about whether that effect occurred, the definition MUST declare a **reconciliation contract**. The contract contains at least:

- **side_effect_subject**: the externally observable subject whose state may have changed
- **intended_state**: the externally observable condition the Action intended to establish
- **observation_producer**: the authoritative observer used to determine the subject's physical state after outcome certainty is lost
- **observation_freshness**: the point in time represented by that observation
- **reconciliation_owner**: the Role or lifecycle owner that decides what the observation means
- **outcomes**: a closed set that can distinguish the meanings *not applied*, *already applied*, *conflict*, and *indeterminate* when those meanings are possible in the domain
- **safe_retry_when**: the condition under which repeating the external Action is safe
- **already_applied_when**: the postcondition that permits progress without repeating the Action
- **conflict_policy**: what happens when the observed state conflicts with both the expected pre-state and the intended state
- **indeterminate_policy**: what happens when the available observation cannot establish whether the intended side effect occurred
- **required_observations**: the minimum observations that must be retained to explain the reconciliation decision afterwards

The names of reconciliation outcomes are domain-specific; the meanings above do not require common enum values. An implementation MUST NOT collapse an **indeterminate** result into **not applied** merely because confirmation was lost.

Every observation used for reconciliation MUST have provenance as defined in Section 3.4.1. The observation MUST come from the external subject or an authoritative observer of that subject; the lost dispatch result alone is not sufficient evidence of the subject's state.

After an ambiguous outcome, the implementation MUST reconcile before redispatching the same side effect. If the effect is established as already applied, the Action is not repeated and progress MAY continue only after its required postconditions are established. If the effect is established as not applied, retry is permitted only when `safe_retry_when` holds. Conflict and indeterminate outcomes follow their declared policies and MUST NOT fall through to blind retry.

If no available observation can establish whether the side effect occurred, the reconciliation result is indeterminate rather than not applied. The definition MAY resolve such a result through intervention, compensation, or another declared Transition; it MUST NOT invent certainty that the observation does not provide.

#### 4.4.2 Irreversibility Boundary

A multi-step lifecycle may contain an external side effect whose successful completion changes which recovery paths remain valid for failures that occur later. When this can occur, the lifecycle definition MUST declare an **irreversibility boundary**.

An irreversibility-boundary declaration contains at least:

- **boundary**: the side effect or observed condition that changes the recovery guarantees
- **crossed_when**: the authoritative observation that establishes that the boundary has been crossed
- **observation_producer**: the producer of that observation and its provenance
- **recovery_before**: the recovery guarantees that hold before the boundary
- **recovery_after**: the recovery guarantees that still hold after the boundary
- **invalidated_recovery_paths**: recovery or rollback paths that MUST NOT be assumed after the boundary
- **owner**: the Role or lifecycle owner responsible for deciding recovery after the boundary
- **failure_policy_after**: the policy used when a later failure occurs after the boundary has been crossed

An irreversibility boundary does not mean that no recovery is possible. It means that the set of recovery guarantees has changed and that later failure handling MUST use the post-boundary contract rather than a pre-boundary assumption.

Whether the boundary has been crossed MUST be represented explicitly as State or Context before later control decisions depend on it. When the external effect that establishes the boundary has an ambiguous outcome, Section 4.4.1 is applied before deciding whether the boundary was crossed.

A compensation or rollback path that is valid only before the boundary MUST NOT be invoked after the boundary unless its own preconditions have been re-established. The irreversibility boundary itself does not need to be represented as a separate State when existing State or Context already expresses the distinction.

No irreversibility-boundary declaration is required when completing the external side effect does not change any recovery guarantee available to later steps.

### 4.5 AUTO Transition

`AUTO` is a transient Event evaluated without waiting for external input.

AUTO evaluation MAY continue until a stable State is reached, but the implementation MUST provide:

- a maximum number of AUTO Transitions within one dispatch
- cycle detection based on State or a State+Context signature
- `FAILED` or a dedicated outcome when the limit or a cycle is detected
- a termination rule for AUTO Action failure

Unbounded recursion MUST NOT be part of the specification.

---

## 5. Projection

### 5.1 Definition

Projection is the boundary that converts raw input into a Canonical Event.

```text
Raw Input -> Parse -> Validate -> Project -> Canonical Event
```

Projection prevents source-specific input formats from leaking into the State machine.

### 5.2 Convergence of Multiple Input Sources

When user input, automated control, an API, and a Worker request the same semantic operation, they SHOULD project to the same Canonical Event.

This allows the same Transition, Guard, and Action to be reused without duplicating domain behavior for each input source.

When inputs converge, Projection MUST NOT erase a distinction required by Section 3.1.1. Inputs may share an Event type if the payload or explicit Context preserves the necessary distinction.

### 5.3 Responsibilities of Projection

Projection MAY perform:

- parsing of raw input
- schema validation
- normalization of Event payloads
- assignment of the source Role
- conversion into an Event type that can be dispatched to the current State

Projection MUST NOT bypass Transitions and modify Context directly.

---

## 6. Event Outcome

### 6.1 Standard Outcomes

An SFA engine SHOULD distinguish at least the following outcomes:

- `APPLIED`: a Transition was selected and applied
- `DISCARDED`: the Event is intentionally ignored in the current State
- `REJECTED`: the Event was recognized but rejected by a Guard, ownership rule, precondition, or policy
- `UNHANDLED`: no Event definition or Transition exists
- `FAILED`: failure occurred after selection, including in an Action, `on_exit`, `on_enter`, or AUTO processing

### 6.2 Difference Between Discard and Reject

An additional click during rapid repeated input, or stale UI input after a process has already completed, MAY be `DISCARDED`.

Identity inconsistency, insufficient authorization, ownership conflict, and unsatisfied mandatory preconditions SHOULD be `REJECTED` because the caller or operator needs to know about them.

An Event that may indicate a missing definition SHOULD be `UNHANDLED` rather than silently discarded.

`UNHANDLED` is a runtime outcome for an Event. Identifying a definition gap during design (Section 3.8) does not require dispatching an Event.

### 6.3 Observability

An Outcome SHOULD be associated with the current State, Event, selected Transition, Guard result, Action, target State, and reason.

When co-satisfiable candidates are declared (Section 4.2.1), the outcome MUST be able to carry **the set of candidates that held in that cycle**. The standard outcomes describe the result of the single selected Transition; they **do not express how many triggers held**. The two MUST NOT be collapsed into the same field.

### 6.4 Aggregation Keys and Their Meaning

When outcomes or events are aggregated, the implementation SHOULD declare **what each aggregation key counts**.

- A key's name may denote only a **subset** of what is actually being counted
- Several events that increase for **different reasons** may be merged into a single key

In either case, a reader of the key's value cannot determine what they are looking at. When a key is renamed or merged, the implementation SHOULD declare **its correspondence to the previous key**. Without that correspondence, a judgement that compares values across the change fails silently.

---

## 7. Roles and Boundary States

### 7.1 Role Ownership

Every State MUST have an owning Role. Examples include `frontend`, `backend`, `worker`, `device`, and `shared`.

A Role MUST NOT directly modify a State owned by another Role. Progress across Role boundaries is expressed through Events and Transitions.

### 7.2 Boundary State

For asynchronous processing or communication between Roles, waiting, pending application, pending cancellation, and similar Boundary States SHOULD be explicit.

A Boundary State restricts acceptable Events and can suppress duplicate submissions and conflicting requests through State structure.

### 7.3 Delayed Events

If a delayed Event arrives when the current State has no corresponding Transition, return `DISCARDED` or `REJECTED` according to the policy determined under step 5 of Section 4.2.

However, when different requests share the same State and Event type, State mismatch alone cannot distinguish an old Event. When necessary, explicit request identity, generation, correlation, or equivalent data is used as part of Context and the Guard contract.

SFA does not prohibit timestamps or sequences themselves. It avoids hiding them outside the state transition model or using them as the sole basis of control.

---

## 8. Runtime Ownership and Preemption

### 8.1 Applicability

A process completed by a single Transition does not require an additional ownership model.

When a process spans multiple Events or multiple turns, or when multiple Policies control the same MachineInstance, runtime ownership MUST be explicit.

### 8.2 Ownership Contract

An ownership contract defines at least:

- owner ID or owner type
- ownership start condition
- Events the owner may emit
- whether another Policy may preempt the owner
- completion condition
- invalidation condition
- failure condition
- the next State or reevaluation policy after release

### 8.3 Preemption

Preemption MUST NOT occur implicitly. When preemption is permitted, the preempting Event, Guard, cleanup Action, and next State are declared as a Transition.

---

## 9. Lifecycle

### 9.1 Scope

Lifecycle covers the creation, start, retention, pause, restoration, termination, and disposal of a State machine instance and its Context.

### 9.2 Lifecycle Boundaries

An implementation SHOULD make the following explicit:

- the unit of MachineInstance creation
- when Context is initialized
- which State is retained across boundaries such as a map, screen, session, or job
- when transient plans or failure memory are discarded
- what information is retained across pause and resume
- which State, Context, and ownership information are included in a checkpoint
- schema validation and invariant validation during restore

Specific keys and persistence mechanisms are domain specifications. SFA requires restored State and Context to belong to the same logical checkpoint and prohibits accepting contradictory combinations.

### 9.3 Reset and Resume

Reset, Resume, and Retry SHOULD be defined as dedicated Events and Transitions or as explicit lifecycle operations, rather than as ambiguous direct assignment.

---

## 10. Invariants and Identity

The correctness of a State machine cannot be guaranteed by the Transition graph alone.

An implementation defines the following invariants when necessary:

- uniqueness of entity identity
- monotonicity of sequences
- consistency of owning Roles
- existence of references inside Context
- consistency of State and Context combinations
- preconditions and postconditions of a transaction
- resource limits

When an invariant is violated, the implementation SHOULD expose the violation as `REJECTED` or `FAILED` rather than continuing with an ambiguous Action.

### 10.1 Invariant Scope and Participants

Invariants divide into those contained within a single instance and those that **span multiple instances**. The latter — mutual exclusion, aggregate limits, ordering relations — cannot be expressed in a per-instance definition.

An invariant that spans multiple instances MUST declare:

- **scope**: `instance` or `cross_instance`
- **participants**: how the set of participating instances is determined (the predicate or index used for evaluation)
- **evaluator**: who performs the check (not an instance, but an actor that can observe the set)
- **cadence**: when the check runs (per Transition, periodically, or at checkpoints)

When a `cross_instance` invariant violation is recorded, the record MUST include **the Context of every participant**. The state of the single instance that happened to detect the violation is not sufficient to determine afterwards whether the violation came from a resource being held twice or from an inconsistency in observation.

### 10.2 Invariant Diagnosability (Forensic Minimum)

For every invariant, the implementation MUST declare the **minimum set of observations required to trace the cause once that invariant is violated**. This is referred to below as the **forensic minimum**.

The declaration contains at least:

- which Events, outcomes, or Context items must remain in order to trace the cause
- the extent (time, instances, resources) over which they must be retained

An implementation that adopts a policy for reducing the volume of observation (Section 12) MUST NOT drop observations listed in the forensic minimum. The policy and the minimum MUST be declared side by side, and **a conflict between them MUST be treated as an error in the definition**.

> A policy for reducing observation volume is a discipline against recording too much; it is not a discipline against recording too little. Without the counterpart, a decision that carries responsibility for an invariant can enter operation without carrying any record of that decision. Declaring the minimum in advance makes this conflict detectable before operation.

The forensic minimum is meaningful **only when the invariant is actually violated**, and is therefore decided independently of the volume of observation during normal operation. Even where aggregate counters are sufficient in normal operation, anything listed in the minimum MUST be recordable individually **at the moment a violation is detected**.

### 10.3 Preconditions for Invariant Validity

An invariant depends on the meaning of the Context items it references. When that meaning varies with configuration — settings, feature switches, operating modes, degraded states — the implementation MUST declare **the precondition under which the invariant holds**.

The declaration contains at least:

- **holds_when**: the configuration under which the invariant holds
- **out_of_scope_when**: the configurations for which validity is not claimed, and what is guaranteed instead in those configurations

A violation observed in a configuration that does not satisfy the precondition MUST NOT be counted as an invariant violation. It MUST be distinguishable as out of scope. Without that distinction, genuine violations are buried in the out-of-scope count.

The same dependency on configuration also appears in a Guard's enforcement mode (enforced versus observed only). Invariants and Guards SHOULD express such preconditions in the same form.

> If the definition does not allow one to decide whether an invariant is broken or simply not claimed for the current configuration, an observed violation has no determinate meaning. A change that alters the meaning of a Context item also requires reviewing the invariants that reference it; recording the precondition makes those invariants traceable from the definition.

### 10.4 Progress Invariants

Every invariant listed in Section 10 states **something that must not happen**. A system can satisfy all of them and still **fail to move forward**. A state that holds only defined Transitions, and remains there because none of them fires, violates no invariant.

Progress is not determined by the Transition graph of a single machine, because **the Event that leaves a state may be one that the machine cannot produce itself**. Progress therefore MUST be treated as a separate subject of declaration and verification.

#### 10.4.1 Declaring Situations That Can Stall

A **situation that can stall** is a state or condition which, once entered, cannot be left unless something external occurs.

Such a situation MUST declare:

- **exits**: the means of leaving it; at least one
- **progress_measure**: the quantity that expresses whether progress is occurring (Section 10.4.3)
- **if_no_exit**: what happens when none of the means takes effect

If repeated failures or rejections leave the situation unresolved, it remains subject to its `if_no_exit` declaration; recording each attempt's outcome as `FAILED` or `REJECTED` does not by itself mean the situation was left.

The place of declaration is **not restricted to States**. In a design where a machine remains under the same condition without changing state, what creates the stall is **the Guard that keeps the Transition from succeeding**. In that case the declaration MUST be placed on the Guard. If States are fixed as the only place of declaration, this form of stall cannot be expressed.

#### 10.4.2 Providers of Exits, and the Condition for Self-Help

Each entry in `exits` MUST declare **the party that makes that means succeed**.

- **provider**: `self` (it can be made to succeed by the machine itself), another Role, or **another instance of the same machine**
- **waits_for**: when the provider is not `self`, the situation of the party being waited on
- **requires_change_in**: the input that must change for the means to succeed, and the owner of that input

Even when `provider` is `self`, if the owner named in `requires_change_in` is not the machine itself, the means is not self-help but **a dependency on another party**. **Repeating the same computation over the same inputs is not an exit.** When a retry is declared as an exit, the declaration MUST state **why the result will differ next time**.

When a self-help means requires acquiring a resource, the implementation SHOULD declare **who can hold that resource**. If the resource can be held by a party in the dependency relation, that means does not succeed in that situation.

When a means of exit depends on **the discretion of another party**, that discretion MUST be declared.

- **may_be_refused**: whether the other party can decline to make the means succeed
- **refused_when**: the conditions under which it declines (a decision the other party prioritises, an invariant the other party upholds)

A means that can be refused MUST NOT be counted as **an exit on its own**. A situation whose `exits` hold only such a means satisfies the `exits` declaration, yet cannot be left as long as the other party keeps refusing.

This form differs from Section 10.4.5. What Section 10.4.5 addresses is a means **whose entry is closed** — one that never succeeds even once. What is addressed here is a means that **succeeds, whose Event arrives, and after which progress still does not occur**. A declaration of reachability cannot exclude this form.

When only means that can be refused are held, one of the following MUST be satisfied:

- at least one means that cannot be refused is held
- `if_no_exit` states what happens when refusal continues

The other party's reason for refusing may be **correct on its own side**. In a design where an invariant the other party upholds takes precedence over this exit, refusal is not a fault but the declared behaviour. This form therefore **is not resolved by correcting the other party's implementation**. Resolving it requires either holding a separate means that cannot be refused, or accepting the consequence of refusal.

#### 10.4.3 The Progress Measure

A `progress_measure` MUST declare:

- **quantity**: the quantity that expresses whether progress is occurring
- **advances_when**: the condition under which the quantity advances
- **resets_on**: the condition under which the quantity returns to its starting point

`resets_on` MUST NOT include **operations the system itself performed in order to make progress**. In a design where the measure resets on each remedy or retry, **the more action is taken, the further away any mechanism triggered by that measure becomes**.

Retries of the same logical operation, re-creations of a child operation, and re-issuing the same request under a new identifier are all such operations and are therefore excluded from `resets_on` by this rule.

A measure SHOULD be derived from **progress itself**. Deriving it from an internal classification or working state allows the measure to move while the externally observable situation does not change.

#### 10.4.4 Cycles in the Dependency Graph

The `waits_for` declarations form **a finite graph whose nodes are the situations that can stall**. This graph can be checked statically.

- when the graph contains a cycle, that cycle MUST contain at least one self-help means **that can succeed within that cycle**
- if every node of a cycle only waits on another party, the system **does not progress** once the cycle is entered
- when a self-help means requires a resource that can be held by a node of the same cycle, that means MUST be counted as **not succeeding for that cycle**

Cycles themselves are not prohibited. What is required is **the ability to distinguish a cycle that can be broken from one that cannot**.

#### 10.4.5 Reachability of Exits

The presence of an `exit` in a definition **does not mean the means is usable**. When another decision closes the entry to that means, a declared means never succeeds even once.

Each entry in `exits` SHOULD carry **the declaration that makes it reachable** (an invariant or an equivalent identifier). When the referenced declaration does not exist, verification MUST treat that means as **one that does not succeed**.

#### 10.4.6 Exits for Machines That Only Detect

A machine that only **detects** an anomaly or a stall MUST declare **to whom the detected fact is handed**.

A state in which detection occurs but no party owns the resolution is the archetypal form of a system that satisfies every invariant and still does not progress.

#### 10.4.7 Attribution of Resolution

When a situation that can stall is left, the implementation SHOULD record **by which means it was left**.

Recording only that it was left makes it impossible to distinguish, after the fact, whether the mechanism took effect or an external circumstance happened to change. The breakdown of attributions is the only material with which the value of holding that mechanism can be measured.

A form that records only the occasions on which a situation was left **retains nothing about an exit that was never taken**. For a situation that holds a means which can be refused (Section 10.4.2), **the number of attempts at that means** SHOULD also be recorded. Without the number of attempts, the breakdown of attributions becomes **a proportion whose denominator counts only the occasions that were left**, and a means that has no effect survives as a means with a record of effect.

#### 10.4.8 Assumptions Behind Progress

A claim of progress holds only under assumptions about the environment. Assumptions such as a periodic process continuing to run, or input continuing to arrive, SHOULD be declared as **the preconditions of progress**.

When a progress guarantee depends on a precondition of the execution environment (for example, that the process or scheduler that delivers or evaluates Events keeps running and keeps reaching that evaluation), the definition MUST declare **who is responsible for observing that precondition**, and **the scope of the guarantee when the precondition does not hold or cannot be observed**.

This declaration does not require an independent monitor or any particular notification mechanism. A limited declaration is valid, for example: "progress is guaranteed only while the event loop runs; its own stoppage is not detected." Where a machine that detects is placed, its handoff is governed by Section 10.4.6. For existing conformance claims, adoption of this declaration follows Section 14.5.

When a precondition is written in absolute time, **its meaning changes in an environment whose execution rate differs from the time base of the subject system**. A precondition that involves time MUST state what that time is measured against.

A mechanism triggered by the passage of time — a periodic sweep, the detection of quiescence, the expiry of a holding period — carries the assumption that **the clock measuring that passage advances**. This assumption SHOULD be declared as:

- **which clock measures it** (the clock of the system, a clock provided by the execution environment, an external cadence)
- **the conditions under which that clock advances**

The execution environment can change how this clock advances. In an execution unit placed in the background, one whose resources are constrained, or one running under replay or acceleration, **the same definition does not necessarily advance at the same rate**.

Therefore, when a mechanism triggered by the passage of time is observed in order to judge it, it SHOULD be confirmed **before the judgement** that the clock is advancing at the assumed rate.

An observation that omits this confirmation cannot distinguish **that no progress occurred** from **that the condition for progress did not hold in the observing environment**. The error that appears in this case points in the direction of the mechanism not working, and therefore **creates a motive to change a correct implementation**. Unless the assumption is confirmed first, changing the implementation leaves the symptom unchanged, and whether the change was warranted cannot be judged either.

> Safety (what must not happen) is a property of the state space and can be checked on the Transition graph. Progress (that a state can eventually be left) depends on assumptions about the environment and is therefore not determined within a single machine. This section does not require a **proof** of progress. What it requires is that **no stall for which nobody holds the duty of exit exists in the definition**. That is a check over a finite graph and can be performed before implementation.

---

## 11. Verifiability

### 11.1 What Static Analysis Can Verify

When definitions are structured, static analysis can detect:

- undefined target States
- recorded definition gaps, references identifying the affected scope, and uses of gap markers as executable targets (Section 3.8)
- unreachable States
- unintended terminal States
- inconsistencies between the Event catalog and Transitions
- broken Guard or Action registry references
- Role boundary violations
- some AUTO cycles
- Transitions made unreachable by priority order
- Transitions that use a Context item in a decision without a declared provenance (Section 3.4.1)
- places where a Context item is produced by something other than its declared producer (Section 3.4.1)
- Context items with the same meaning being computed in two or more places (Section 3.4.1)
- observations listed in a forensic minimum being dropped by a policy for reducing observation volume (Section 10.2)
- a `cross_instance` invariant that lacks a participants, evaluator, or cadence declaration (Section 10.1)
- a Guard that contains an approximation but lacks a `breaks_when` declaration (Section 3.6)
- an invariant that references configuration-dependent Context items but lacks a validity precondition (Section 10.3)
- multiple candidates for the same Event that can hold at once without a co-satisfiability declaration (Section 4.2.1)
- a situation that can stall but lacks an `exits`, `progress_measure`, or `if_no_exit` declaration (Section 10.4.1)
- an `exits` set whose only autonomous means is the passage of time (Section 10.4.2)
- a `progress_measure` whose `resets_on` includes an operation of the system itself (Section 10.4.3)
- a cycle in the dependency graph with no self-help means that can succeed within that cycle (Section 10.4.4)
- a machine that only detects, without a declaration of where its findings are handed (Section 10.4.6)
- a mechanism triggered by the passage of time, without a declaration of the clock that measures it and the conditions under which that clock advances (Section 10.4.8)
- a progress guarantee that depends on a precondition of the execution environment but lacks a declaration of who observes that precondition or of the guarantee's scope when it does not hold or cannot be observed (Section 10.4.8)
- an implementation that references a judgement its machine declared it does not own (Section 3.7)
- a control on the intent-breaking side that lacks a declaration of the diagnostic it expects (Section 11.1.1)
- a record that names a machine for which no definition exists (Section 12.1)
- a situation whose `exits` hold only means that can be refused, without a consequence for continued refusal (Section 10.4.2)
- an external side-effect Action declared as capable of losing outcome certainty but lacking a reconciliation contract, a distinct indeterminate policy, or a safe-retry condition (Section 4.4.1)
- a lifecycle in which a completed external side effect is declared to invalidate a later recovery path but no irreversibility boundary is declared (Section 4.4.2)
- a claimed scope of conformance that lacks a declaration of the population of that scope (Section 14.4)

### 11.1.1 Conditions the Checks Themselves Must Meet

Static analysis MUST NOT **silently drop its subject**.

- it MUST report **the number of elements it examined** and **the forms it could not examine**
- it MUST NOT return success when the subject set is empty; empty means "nothing has been checked yet", not "there is no problem"
- it MUST NOT collapse **the absence of a subject** and **the check's failure to reach its subject** into the same result. When the subject could not be reached, the check MUST report **unreachable**, which is neither success nor failure

When the existence of the subject is determined outside the check — when the subject is a running system, an external surface, or a generated artifact — the check SHOULD declare **how it identified the subject** and **by what independent path it confirmed that the subject exists**.

When absence and unreachability are collapsed, a report of "no subject" is read as **the subject being absent rather than the check being defective**. Such a report is not treated as a failure, and **subjects that were never examined pass alongside those that were**.

When definitions exist in more than one storage format or notation, a check MUST either handle all of them or **state explicitly which forms it did not handle**. A check that looks at only one form passes while overlooking the other.

A check whose subject is a set of declarations MUST report **the total number of declarations** and **the number the check reached**. "No violations" does not distinguish the result of examining every declaration from the result of examining only some of them.

When declarations with the same meaning are permitted in more than one place, the number reached is determined by **the number of places the check knows about**. A check that knows only one place treats declarations placed elsewhere as **declarations that do not exist**. What this produces is not a failure but a pass.

The total number of declarations MUST be counted **by a path independent of the check** (Section 14.4). If the total is counted by the check's own way of searching, declarations it could not reach fall out of the total as well, and the reach ratio is always 100%.

### 11.1.2 The Inventory of Checks

For any given subject, the following three MUST be distinguishable:

- **no check is applied** (no check exists yet, or the check is switched off)
- **a check is applied and there is no violation**
- **a check is applied but could not reach the subject** (Section 11.1.1)

The third is addressed by Section 11.1.1 as a duty of the check itself. The first is **not a result of any individual check but a property of the set of checks**, and appears in no check's output.

Therefore, when checks are introduced progressively, **which check is applied to which subject** MUST be declared outside the checks. Without this declaration, **a subject not yet checked has the same outward form as a subject with no violation**.

In a design where checks can be switched off — where they are enabled or disabled per subject — **the fact of being switched off MUST itself be observable**. If a check that is switched off merely stays silent, being switched off and passing produce the same result.

A check whose subject is the **structure** of an implementation — the position of a call, the number of branches, the order of statements — MUST declare in the check itself **what that structure protects**.

A check that pins structure can fail on a refactoring that preserves intent. Without the declaration, the only remaining option is to weaken the failing check, and **the property that structure protected is lost silently**.

A check that pins structure SHOULD carry controls in both directions:

- **it does not fail on an implementation that changes the structure but preserves the intent**
- **it does fail on an implementation that breaks the intent**

One direction alone does not establish what the check protects.

The control on the intent-breaking side is **not satisfied by the mere fact that it failed**. Such a control MUST declare **the diagnostic that is expected to appear for that particular way of breaking the intent** — the name of the failing item, the identifier of the diagnostic, the kind of failure, or an equivalent. A control that fails for a reason other than the one declared MUST NOT be treated as passing.

A control that does not examine the reason **is also satisfied by a defect in the check itself**. If the procedure that breaks the intent is itself wrong, or if it does not break the subject at all, the condition is still met as long as some failure occurs. The number of controls then grows while **the set of properties actually established does not**.

When several controls **all fail for the same reason**, they do not break the intent independently. The number of controls MUST NOT be used as evidence for the breadth of what was established.

### 11.2 What Static Analysis Alone Cannot Guarantee

The following require runtime tests, contract tests, property tests, simulation, or equivalent methods:

- the implementation of Guards and Actions
- success of external side effects
- identity and transaction consistency
- performance, memory, and timeouts
- physical calculations, numerical calculations, and AI search results
- lifecycle defects that depend on real data
- whether a reconciliation observation actually describes the intended external subject with sufficient freshness, and whether the resulting reconciliation outcome matches the subject's physical state (Section 4.4.1)
- whether a recovery path declared as available after an irreversibility boundary actually remains physically usable in the target environment (Section 4.4.2)
- the soundness of an approximation contained in a Guard (whether its `breaks_when` condition actually holds is checked against the real data of the subject)
- that a declared exit actually produces progress (a means that can be refused (Section 10.4.2) can satisfy both its declaration and its reachability and still never produce progress; the ratio of attempts to occasions left can only be obtained by observing execution)

SFA does not claim that every bug can be guaranteed away through static analysis alone.

Even complete coverage of State and Event combinations cannot by itself establish that the model distinguishes input histories correctly before they converge. For example, a test that sets the previous value directly in Context can miss a failure to update that value on the actual input path (Section 11.3.1).

When no engine executes the definitions — that is, when the definitions are used only as a design and verification baseline — **the fact that verification has covered every declared Transition is not evidence that the implementation performs those Transitions**. In that case, verification is placed not on Transition coverage but on the correspondence between Guards, invariants, and the mechanism (where each declared decision is actually made).

For both generated code and direct evaluation, tests SHOULD exercise the actual input path and check the values compared, candidate order, selected Action, and effects against the definition. Successful code generation alone cannot establish that a boundary matches the domain specification.

### 11.3 Recommended Contract Tests

- Outcome for each State × Event combination
- A/B tests for Guard success and failure
- Truth values of evaluated Guards, the selected Transition, and which Actions run or are skipped at and on each side of a boundary. Derive expectations from the domain specification, independently of the expression under test (Section 15.2).
- Outcome and reason when there are no candidates or all Guards fail, covering conflicting policies, known delayed Events, and unknown Events (Sections 4.2 and 7.3)
- For each input in the example in Section 4.2.1, verify that only B's Action runs, exactly once, and that the recorded set reflects the candidates that held at selection
- Transition execution order
- State and Context after Action failure
- AUTO limits and cycle detection
- Role boundaries
- ownership start, completion, invalidation, and preemption
- checkpoint and restore consistency
- replay of the same fixture in systems that support deterministic replay
- **that values are produced as declared by their provenance** (replacing the declared producer changes the decision)
- **that the forensic minimum is satisfied** (violate an invariant deliberately and confirm that the cause can be traced using only the declared observations; if it cannot, the declared minimum is incomplete)
- **that a `cross_instance` invariant violation record contains the Context of every participant**
- **that a Guard's `breaks_when` condition is actually exercised** (create the condition under which the approximation fails and confirm that it fails in the declared `on_break` direction; if the condition cannot be created, the `breaks_when` declaration is wrong)
- **that a violation in a configuration which does not satisfy an invariant's precondition is treated as out of scope rather than as a violation** (Section 10.3)
- **that an exit which can be refused is actually refused** (create the situation in which the other party refuses under its `refused_when` condition and confirm that the declared `if_no_exit` consequence appears; Section 10.4.2)
- **that an ambiguous external side-effect outcome is reconciled before retry** (exercise at least an applied-but-unobserved case and a not-applied case; confirm that an already-applied effect is not repeated, that retry occurs only under `safe_retry_when`, and that conflict or indeterminate outcomes do not become blind retry; Section 4.4.1)
- **that an irreversibility boundary changes the recovery policy** (exercise a later failure both before and after the boundary; confirm that a recovery path invalidated by the boundary is not used after it unless its preconditions are independently re-established; Section 4.4.2)
- **that a record naming a machine with no definition has its claim withheld without the record being dropped** (Section 12.1)

#### 11.3.1 Testing Histories with a Common Continuation

When the required behavior depends on history, verification SHOULD use the following comparison.

1. Choose two histories and a common continuation from the domain specification. Determine what should differ and when, independently of the Transition definitions under test.
2. Replay each history separately from the same initial conditions. Supply inputs upstream of the point where the distinction could be lost, letting the actual producer generate the values used in the decision.
3. Apply the common continuation and compare each run with its expected results at each observation point. Check for prohibited side effects as well.
4. Check that deliberately erasing the required distinction produces the expected diagnostic. Also check a change of representation that preserves the distinction (Section 11.1.2).

If a result differs from its expected value, determine whether the necessary information was lost before the decision or was available but used incorrectly by a Guard or Action. Agreement on the selected pairs of histories does not establish agreement on untested histories.

---

## 12. Trace and Explainability

An SFA implementation SHOULD be able to output a Transition trace.

```json
{
  "from": "FE_READY",
  "event": "SUBMIT",
  "guard": "can_submit",
  "action": "start_submission",
  "to": "FE_WAITING_BE",
  "outcome": "APPLIED"
}
```

On failure, it is desirable to trace the State, Event, Guard, Action, Role, ownership, and reason.

A Trace is not a substitute for the specification. It is an observability asset used to verify that definitions and execution results agree.

An implementation that adopts a policy for reducing the volume of observation — which Events are aggregated instead of recorded individually, and what is not retained — declares that policy in the definitions. The policy MUST cover **only what may be dropped**. Observations listed in an invariant's forensic minimum (Section 10.2) are outside the scope of the policy, and a conflict between the policy and the minimum MUST be treated as an error in the definition.

When Context used in a decision is included in a Trace, it is desirable that the **provenance** (Section 3.4.1) be traceable as well as the value. The value alone does not distinguish a wrong decision from a decision made on a wrongly produced value.

### 12.1 Backing for a Record That Names a Machine

When a record names the machine it belongs to, **that name MUST be the identifier of a definition**. A record that names a machine for which no definition exists MUST NOT have its claim **accepted**.

When a claim is not accepted, **the record itself MUST NOT be dropped**. Dropping it makes it impossible to distinguish the mechanism not running from the claim having no backing. What is withheld is the claim alone; the record is retained, carrying a statement that its claim has no backing.

Verification of backing MUST hold **two directions separately**.

- **claim → definition**: that a definition exists for the name claimed. This is a static check over definitions and implementation, and can be performed without running the system
- **definition → claim**: that a definition declares an observation for which no record ever appears (a corollary of Section 10.4.6). This requires observing execution

The two MUST NOT be collapsed into a single check. Collapsing them gives the same treatment to **what can only be learned by running the system** and **what is knowable the moment it is written**, and defers an error detectable statically until execution.

A claim without backing **produces no row in the table that reconciles definitions against records**. Seen from that table, the name is not "a machine with zero observations" but **a machine that does not exist**. That is, **a claim without backing has the same outward form as the absence of records**. This form stays silent until a check is added for it.

When a claim without backing is found, there are **two remedies**.

- **place a definition**: when the entity named is a party that holds states
- **stop claiming**: when the entity named holds no states (the Context of another machine, a mark, a unit of aggregation)

The criterion for the choice is **whether the entity is a party that holds states**. Placing a definition MUST NOT be treated as the only correct remedy. A change that gives states to an entity which holds none appears to satisfy the requirement of explicitness in Section 2.1, yet can create a form that an existing invariant has named and prohibited (Section 10.3). This judgement is made on the same material as Section 3.7 (judgements not owned).

---

## 13. Reference Metamodel

The following is a reference schema. It does not require a specific implementation language or storage format.

```json
{
  "state_id": "FE_READY",
  "role": "frontend",
  "description": "Can accept submit",
  "on_enter": null,
  "on_exit": null,
  "next_transitions": [
    {
      "event": "SUBMIT",
      "guard": "can_submit",
      "action": "start_submission",
      "target_state": "FE_WAITING_BE",
      "outcome_policy": "REJECT_IF_GUARD_FALSE"
    }
  ]
}
```

Example of a definition gap during design (Section 3.8). The fields `before` and `after` refer to known boundaries. Omit `after` when the successor is unknown. Keep this information separate from executable `next_transitions`.

```json
{
  "definition_gap": {
    "kind": "specification",
    "before": "STARTUP",
    "after": "TERMINATION",
    "missing": "Work to perform after startup and the conditions for finishing it",
    "basis": "The requirements specify only startup and termination"
  }
}
```

Example of Event projection:

```json
{
  "raw_source": "button.click",
  "projector": "project_submit_click",
  "canonical_event": "SUBMIT"
}
```

Example of a Context item and its provenance (Section 3.4.1):

```json
{
  "context_item": "pending_chunk_count",
  "meaning": "Number of chunks not yet confirmed",
  "origin": "observation",
  "producer": "upload_progress_reader.read()",
  "freshness": "same_transition",
  "used_by": ["can_finalize"]
}
```

Example of an invariant declaration (Sections 10.1, 10.2, and 10.3):

```json
{
  "invariant_id": "one_writer_per_resource",
  "statement": "At most one instance holds the write right for a given resource",
  "scope": "cross_instance",
  "participants": "All instances holding the same resource_id",
  "evaluator": "resource_registry",
  "cadence": "periodic",
  "holds_when": "Configurations in which the write right is acquired through a single registry",
  "out_of_scope_when": "Configurations in which each instance acquires independently (duplication is only detected there)",
  "forensics": {
    "required_records": [
      "The Event that granted the write right, and to whom and when",
      "The Context of every participant at the moment of detection"
    ],
    "retention": "Wide enough to identify the counterpart around the moment of detection"
  }
}
```

Example of a Guard contract (Section 3.6):

```json
{
  "guard": "can_finalize",
  "predicate": "pending_chunk_count == 0",
  "enforced": { "strict_mode": true, "lenient_mode": "observe_only" },
  "approximation": {
    "approximated": "The full set of chunks should be examined, but only the aggregate at the last observation is examined",
    "valid_when": "No chunk is added during the observation interval",
    "breaks_when": "Configurations in which a new chunk can be added after the observation",
    "on_break": "admits incorrectly"
  }
}
```

Example of an ownership policy:

```json
{
  "owner": "UPLOAD_SESSION",
  "starts_on": "UPLOAD_ACCEPTED",
  "allowed_events": ["CHUNK_READY", "CANCEL", "UPLOAD_FAILED"],
  "preemptible_by": ["CANCEL"],
  "completes_on": "UPLOAD_COMPLETED",
  "invalidates_on": ["SESSION_EXPIRED", "SOURCE_CHANGED"]
}
```

Example of judgements not owned (Section 3.7):

```json
{
  "does_not_own": [
    {
      "judgement": "deciding whether a resource may be released",
      "owned_by": "resource_registry.one_writer_per_resource",
      "rationale": "the release decision is kept in one place on the resource side; re-deciding here puts the rule in two places"
    },
    {
      "judgement": "measuring elapsed time",
      "owned_by": "progress_watch.dwell_is_measured_by_position",
      "rationale": "the definition of the measure is kept in one place; counting here creates a second measure"
    }
  ]
}
```

Example of co-satisfiable candidates (Section 4.2.1):

```json
{
  "event": "RETRY_WINDOW_ELAPSED",
  "guard": "retry_budget_left",
  "action": "discard_and_recompute",
  "target_state": "FE_RECOMPUTING",
  "co_satisfiable_with": ["escalation_selected"],
  "why_one_is_chosen": "both perform the same operation (discard the current result), so one is sufficient",
  "must_record": ["escalation_selected"]
}
```

Example of a situation that can stall (Section 10.4):

```json
{
  "situation": "FE_WAITING_BE",
  "can_stall": true,
  "progress_measure": {
    "quantity": "number of confirmed chunks",
    "advances_when": "a new chunk was confirmed",
    "resets_on": ["new_usage_session_started_by_external_actor"]
  },
  "exits": [
    {
      "event": "CHUNK_CONFIRMED",
      "provider": "other_role",
      "of_role": "backend",
      "waits_for": "BE_QUEUED.capacity_available",
      "may_be_refused": true,
      "refused_when": "the backend prioritises the consistency invariant it upholds",
      "attempts_recorded_as": "chunk_confirmation_requested"
    },
    {
      "event": "DISCARD_AND_RECOMPUTE",
      "provider": "self",
      "requires_change_in": { "what": "the set of inputs", "owned_by": "self" },
      "resource": { "what": "the scratch area used for recomputation", "held_by": [] },
      "reachable_because": ["upload_policy.recompute_is_always_permitted"]
    }
  ],
  "if_no_exit": "the session stays valid, makes no progress, and keeps holding its resource"
}
```

Example of a claimed scope of conformance (Sections 14.4 and 14.5):

```json
{
  "claimed_level": "core_sfa",
  "population": {
    "machines": ["upload_session", "chunk_ledger", "upload_progress_watch"],
    "enumerated_by": "the definition registry (the list of definitions enumerated at load time)",
    "excluded": [
      {
        "machine": "legacy_transfer_queue",
        "reason": "the definition was extracted from code and the SSOT remains on the code side (Section 3.5)"
      }
    ]
  },
  "enforced_requirements": ["explicit_state", "declared_transition", "observable_outcome"],
  "declared_but_not_enforced": [
    { "requirement": "context_provenance", "adoption": "2 / 3", "enforce_when": "3 / 3" }
  ]
}
```

Example of a check whose subject is structure (Section 11.1.1):

```json
{
  "check": "resource_release_is_dominated_by_the_registry",
  "target": "every place that calls release",
  "protects": "that the decision to release is made in one place",
  "pinned_structure": "a query to the registry appears before the release call",
  "controls": {
    "refactor_keeps_intent": "does not fail when the query is moved to the function entry",
    "intent_broken": "fails when the query is removed",
    "intent_broken_diagnostic": "release_without_registry_lookup"
  },
  "subject_reach": {
    "identified_by": "enumeration of the places that call release",
    "existence_confirmed_by": "the list of release entry points published by the registry"
  }
}
```

---

## 14. Conformance Levels

### 14.1 Core SFA

An implementation conforms to Core SFA when it provides:

- Explicit State
- the ability to distinguish input histories for which the specification requires different behavior (Section 3.1.1)
- Canonical Event
- Declared Transition
- Pure Guard / Controlled Action
- a defined Transition evaluation order
- observable Event outcomes
- a declared provenance for every Context item used in a decision (Section 3.4.1)
- a contract determining each Guard's truth value and evaluation against common input values within each candidate selection (Sections 3.6.1 and 4.2)
- a declared validity range and breaking condition for every Guard that contains an approximation (Section 3.6)
- a declared forensic minimum for every invariant it defines (Section 10.2)
- a declared precondition wherever the validity of an invariant depends on configuration (Section 10.3)
- a co-satisfiability declaration, and an outcome able to retain the candidates that held, wherever multiple candidates for the same Event can hold at once (Sections 4.2.1 and 6.3)
- a declared `exits`, `progress_measure`, and `if_no_exit` for every situation that can stall (Section 10.4.1)
- a declared provider for every entry in `exits`, and a declared `requires_change_in` wherever self-help is claimed (Section 10.4.2)
- a declaration of who observes each execution-environment precondition on which a progress guarantee depends, and of the guarantee's scope when that precondition does not hold or cannot be observed (Section 10.4.8)
- a reconciliation contract wherever an external Action can have an ambiguous outcome (Section 4.4.1)

### 14.2 Distributed SFA

In addition to Core SFA, a Distributed SFA implementation provides:

- Role ownership
- Boundary States
- inter-Role Events
- request identity or an equivalent asynchronous consistency contract
- a declared scope, participants, evaluator, and cadence for every `cross_instance` invariant (Section 10.1)
- a declaration of the judgements not owned and where they are owned, wherever judgements are divided across machines (Section 3.7)
- a declared `waits_for` for every stall whose exit provider is not the machine itself (Section 10.4.2)
- a check that every cycle in the dependency graph can be broken (Section 10.4.4)
- a declaration of where findings are handed, for every machine that only detects (Section 10.4.6)

### 14.3 Long-Running SFA

In addition to Core SFA, a Long-Running SFA implementation provides:

- runtime ownership
- completion, invalidation, and preemption rules
- a lifecycle policy
- a consistency contract when checkpoints or resume are used
- an irreversibility boundary wherever a completed external side effect changes the recovery guarantees available to later lifecycle steps (Section 4.4.2)

Conformance levels do not indicate superiority. They describe the scope appropriate to the complexity of the system.

### 14.4 The Claimed Scope of Conformance

Conformance is **not claimed for a system as a whole**. A claim of conformance MUST declare **the scope over which it is claimed**.

The scope MUST be **enumerable as a set of machines**. A claim that "this system conforms to Core SFA" cannot be checked unless how many machines the system holds is settled.

A claimed scope therefore requires **a declaration of its population**.

- **which machines fall within the scope**
- **how that set was determined** (the basis of the enumeration)
- **which machines were placed outside the scope, and why**

The declaration of the population MUST be held **separately from the way the checks search** (Section 11.1.1). If the set of definitions a check happened to find is taken as the population, **definitions it could not find do not enter the population either**, and the adoption ratio is always 100%.

Without a declared population, the denominator of the adoption ratio is undetermined. The number of declarations satisfied can still be counted, but **the number not satisfied cannot**. Because a claim of conformance includes the claim that nothing is left unsatisfied, a claim without a denominator cannot be checked.

If a definition gap (Section 3.8) prevents determining whether a conformance requirement is met, the requirement MUST NOT be counted as satisfied. Exclude gap markers and explanatory links from counts of executable States and Transitions. An empty list of recorded gaps provides no evidence about unexamined areas.

### 14.5 Progressive Adoption

The requirements of a conformance level cannot always be applied to an existing system at once. When they cannot, the following two MUST be distinguished:

- **the requirement is not satisfied**
- **the requirement is not yet enforced** (declarations are still being collected)

When adoption is progressive, the following SHOULD be declared:

- **which requirements are currently enforced** (per machine, or per scope)
- **the adoption ratio of the declarations for requirements not yet enforced**
- **the condition for switching a requirement to enforced**

This declaration MAY be the same one required by Section 11.1.2 (the inventory of checks). "Which requirements are enforced" and "which checks are applied" state the same fact from the requirement side and from the check side.

A requirement MUST NOT be added while the adoption ratio goes unmeasured. The number of requirements **can grow independently of the number of declarations satisfied**. Without measuring adoption, each added requirement moves the system further from conformance, and **a state in which no requirement is satisfied has the same outward form as a state with few requirements**.

The stage of adoption itself runs counter to the requirement of explicitness in Section 2.1. Section 2.1 works in the direction of adding declarations, whereas progressive adoption **permits a scope from which declarations are not yet required**. Without permitting this direction, an existing system is wholly non-conformant before its first declaration is written, and **the adoption ratio ceases to be a usable measure**.

---

## 15. Non-Normative Application Examples

Games, Web UIs, distributed processing systems, and device-control systems may all be application examples of SFA.

For example, a design in which manual input and an automated Controller project to the same Canonical Event and share an existing Transition demonstrates the benefit of Projection. However, concrete Event names, keys, screens, persistence methods, and domain rules are not part of the common SFA specification.

Application examples are used to explain and verify the common specification. Application-specific rules MUST NOT be introduced into the normative specification without first being abstracted into a general principle.

### 15.1 Rising Edges While Notifications Are Enabled

Initially, notifications are disabled and the previous value is 0. Each `SAMPLE(v)` supplies either 0 or 1 and updates the previous value even while notifications are disabled. A change from 0 to 1 produces exactly one notification if notifications are enabled. No other sample produces a notification. `ENABLE` enables notifications and preserves the previous value.

| Input history | First common input `ENABLE` | Second common input `SAMPLE(1)` |
| --- | --- | --- |
| `SAMPLE(0)` | No notification | Change from 0 to 1. One notification |
| `SAMPLE(1)` | No notification | Value remains 1. No notification |

Both runs end with notifications enabled and a previous value of 1. Comparing only the final states would miss the difference in notification counts. Dropping samples while notifications are disabled leaves the previous value at 0 in the second run, producing one extra notification. Keeping the previous value in Context even while disabled lets the machine compare it with the incoming value before updating it.

### 15.2 Whether a Deadline Is Inclusive

A request starts processing only if received strictly before its deadline. Both times are integers in milliseconds from the same origin on the same clock. The machine stores the deadline `d` in Context when it starts waiting. The input producer reads the receipt time `t` once when the input arrives and includes it in the Event. This example assumes both values are available.

While waiting, evaluate the following candidates for the same Event in order.

1. If `t >= d`, enter the expired State without starting processing.
2. If `t < d`, enter the processing State and start processing once.

For `d = 100` and `t = 99`, the first Guard is false, so the second candidate is selected. Even if the clock advances to 100 during evaluation, both candidates use 99. For `t = 100` and `t = 101`, the first candidate is selected. Testing only 99 and 101 misses an implementation that accepts requests exactly at the deadline.
