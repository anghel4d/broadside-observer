---
title: "Push-Pull Functional Reactive Programming"
authors:
  - "Conal Elliott"
year: 2009
venue: "Proceedings of the 2nd ACM SIGPLAN Symposium on Haskell (Haskell '09), Edinburgh"
arxiv: null
doi: "10.1145/1596638.1596643"
source: "https://conal.net/papers/push-pull-frp/"
version_reviewed: "Author PDF from conal.net, read in full: FRP semantics of behaviours and events, the move from semantics to implementation via type class morphisms, future values and their time type, reactive values (`Stepper`) and events as futures of reactive values, time functions (`Fun t a = K a | Fun (t -> a)`), behaviours as the composition `Reactive ∘ Fun Time` (reactive normal form), improving values for time, unambiguous choice (`unamb`) built on a thread race, related work and future work"
topics:
  - "functional-reactive-programming"
  - "push-pull-evaluation"
  - "incremental-computation"
  - "denotational-design"
  - "futures"
  - "haskell"
  - "event-systems"
seed_rank: 2897
seed_batch: "archive-2026-12-16"
reviewed: "2026-12-16"
pool: "languages"
relevance_score: 7
lineage: incremental-computation
cites:
  - title: "Functional reactive animation"
    url: "https://doi.org/10.1145/258948.258973"
    year: 1997
    arxiv: null
    doi: "10.1145/258948.258973"
  - title: "Functional reactive programming, continued"
    url: "https://doi.org/10.1145/581690.581695"
    year: 2002
    arxiv: null
    doi: "10.1145/581690.581695"
  - title: "Functional reactive programming from first principles"
    url: "https://doi.org/10.1145/349299.349331"
    year: 2000
    arxiv: null
    doi: "10.1145/349299.349331"
  - title: "Indeterminate behavior with determinate semantics in parallel programs"
    url: "https://doi.org/10.1145/99370.99402"
    year: 1989
    arxiv: null
    doi: "10.1145/99370.99402"
  - title: "Comprehending monads"
    url: "https://doi.org/10.1145/91556.91592"
    year: 1990
    arxiv: null
    doi: "10.1145/91556.91592"
  - title: "Denotational design with type class morphisms (LambdaPix TR 2009-01)"
    url: "https://conal.net/papers/type-class-morphisms/"
    year: 2009
    arxiv: null
    doi: null
see:
  - "644-comprehending-monads"
---

# Push-Pull Functional Reactive Programming

## One-sentence takeaway

Split a time-varying value into a discrete part that changes only at events (a "reactive value": a current value `Stepper` a future event) and a continuous part between events (a time function that is either a constant `K a` or a real function of time), so that a behaviour is `Reactive (Fun Time a)`: changes are pushed (recomputation happens only, and immediately, when an input event fires) while continuous phases are pulled by sampling, and constant phases cost nothing at all.

## Why it matters here

Game simulations and UIs are exactly the mixed case the paper targets: most state is piecewise constant (orders issued, units selected, buildings finished) with stretches of continuous change (movement, timers, animation curves). Pure polling recomputes everything every frame; pure callbacks lose the clean semantics. The `Reactive ∘ Fun` normal form is a compact design rule for an engine's reactive layer (GRID COMMAND UI bindings, ano-level reactive values): store "value until next event" as data so it caches for free, mark constant segments explicitly so downstream work can be skipped, and only evaluate a function of time when something actually samples it. Deterministic replay also benefits, since all discrete change is an explicit event stream. The engine bridges are mine; the paper's implementation is a Haskell library.

## Key ideas

- **Semantics first.** A behaviour means a function of time; an event means a time-ordered list of occurrences. Every interface (Functor, Applicative, Monad, Monoid instances) is specified so that its meaning is the corresponding instance on the semantic model ("type class morphisms"), so the implementation can be derived and checked against the meaning.
- **Future values.** An event occurrence is a future: a pair of a time and a value, where the time may not be known yet. Futures form a Monoid (earliest wins), Functor, Applicative and Monad, with semantics given by the time-pairing instances.
- **Events and reactive values define each other.** ``data Reactive a = a `Stepper` Event a`` and `newtype Event a = Ev (Future (Reactive a))`: an event is a future of "first value, then the rest", and peeling occurrences off is just pattern matching. Reactive values are purely data, so they are cached automatically.
- **Time functions with constant detection.** `data Fun t a = K a | Fun (t -> a)` lets `fmap` and `<*>` propagate constants (dynamic constant propagation), so a behaviour that is constant between events never gets sampled.
- **Improving values and unambiguous choice.** Times are Burton's improving values: you can learn "the time is at least t" before knowing it exactly, which lets the earlier of two events be decided as soon as possible. The required `min` on partially known times is implemented with `unamb`, a determinate choice between two semantically equal values computed by racing two threads and taking whichever finishes.

## Caveats

There is no benchmark in the paper: the future-work list asks for testing, measurement and tuning in a complex application, so the efficiency claims are design arguments, not numbers. The improving-value machinery leans on Haskell laziness, threads and `unsafePerformIO` (`unamb` races two computations); porting it to a strict engine language means replacing it with explicit event scheduling, and the race-based choice is not something to put inside a lockstep simulation. Time functions are only cached when constant, and the paper assumes temporally monotonic sampling (non-monotonic access is left as future work). The paper itself asks whether the ideas transfer to arrow-based FRP formulations, which it does not attempt.

## Links

- Paper page (author): https://conal.net/papers/push-pull-frp/
- Author PDF (as read): https://conal.net/papers/push-pull-frp/push-pull-frp.pdf
- DOI (Haskell Symposium 2009): https://doi.org/10.1145/1596638.1596643
