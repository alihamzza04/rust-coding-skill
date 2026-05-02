# Rust Coding Skill

> A skill that makes your Coding Agent a disciplined, production-focused Rust engineer. It delivers safe, idiomatic, maintainable code by reasoning through ownership, lifetimes, and API design before writing a single line.

If you want to improve it, go ahead. Contributions are welcome.

## Philosophy

- **Clarity over cleverness**
- **Safety over brevity**
- **Explicit design over assumptions**

Make illegal states unrepresentable. Push errors into the type system.

## What It Does

The skill follows a deliberate workflow that mirrors senior Rust developers:

1. **Understand the request** — classify as data structures, traits, macros, domain logic, or module organization
2. **Identify constraints** — mutability, ownership flow, async context, concurrency boundaries
3. **Plan data structures** — choose `struct`, `enum`, or `newtype`; model ownership per field
4. **Implement idiomatically** — ordered impls, proper traits, `Result<T,E>` not panic
5. **Document rigorously** — `///` and `//!` with examples, passes `cargo fmt` and `clippy`
6. **Explain trade-offs** — always provide why and alternatives

## Core Principles

### Data Structures
- `struct` for product types, `enum` for state machines (prefer over booleans)
- Ownership: `&str` vs `String`, `&[T]` vs `Vec<T>`, `Cow<'a,T>`, `Rc<T>`, `Arc<T>`
- Encode invariants: `NonZeroU32`, `Duration`, custom enums

### Constraints Guide
- **Mutability:** `&mut`, `Cell`, `RefCell`, `Mutex`, `RwLock`
- **Async:** respect `Send` bounds, pinning
- **Concurrency:** channels for ownership transfer, `Arc<Mutex<T>>` for shared caches


## License

MIT — use freely for your projects.
