# CLAUDE.md

Rust genetic algorithm library: Genotype (search space, `src/genotype/`), Fitness
(search goal, `src/fitness/`), Strategy (search method: Evolve, HillClimb,
Permutate, `src/strategy/`).

[AGENTS.md](AGENTS.md) is the guide for external agents *using* the library
(decision matrices, constructor reference, templates, gotchas). It ships with
the crate, so keep it current when the public API changes.

## Design decisions

- `FitnessValue` is `isize`, not `f64`: staleness detection needs equality
  checks on the best fitness score.
- Genes mean something to the user. A gene never holds a value outside the
  user's configured allele range: their fitness may not survive a value it did
  not allow. And the user is never made to restate bounds in library terms:
  when a configuration needs normalizing (Discrete with fractional bounds),
  normalize once in `try_from`, so every consumer is right by construction. A
  builder error is only for configurations with no valid reading (empty range).
- Framework overhead is mostly Crossover; in practice Fitness dominates. Measure
  with a reporter before optimizing the framework.

## Conventions

- `//` comments by default; `///` only for documentation users actually consume
  (builder `with_*` methods, strategy top-level docs with usage examples).
  Private methods, implementation notes and struct fields get `//`, also `pub`
  config fields: users reach those through builders, so rustdoc on them only
  clutters the public surface.
- Tests use `.with_rng_seed_from_u64(0)` for deterministic results.
- Run examples with `--release`; debug builds are too slow to judge them.
