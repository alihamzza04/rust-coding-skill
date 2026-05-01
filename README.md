# Rust Coding Skill

> A Claude skill that makes you a disciplined, production-focused Rust engineer. It delivers safe, idiomatic, maintainable code by reasoning through ownership, lifetimes, and API design before writing a single line.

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

### Implementation Pattern
```rust
impl User {
    // 1. Constructors
    pub fn new(...) -> Self { ... }
    // 2. Getters
    pub fn id(&self) -> u64 { ... }
    // 3. Mutators
    pub fn rename(&mut self, ...) { ... }
    // 4. Domain logic
}
```

- Implement `Debug`, `Display`, `From`, `TryFrom`, `Default`
- Return `Result`, use `?` operator
- Keep functions < 30 lines

### Constraints Guide
- **Mutability:** `&mut`, `Cell`, `RefCell`, `Mutex`, `RwLock`
- **Async:** respect `Send` bounds, pinning
- **Concurrency:** channels for ownership transfer, `Arc<Mutex<T>>` for shared caches

## Usage with Claude

Paste this skill into Claude's Custom Skills or use the `rust_coding_skill.md`:

> "Design a thread-safe cache in Rust"
> "Refactor this to idiomatic Rust"
> "Explain builder vs constructor trade-offs"

Claude will:
- Reason ownership first, types second, code last
- Provide idiomatic code with explanations
- Suggest alternatives with trade-offs

## Files

- `rust_coding_skill.md` — full skill instructions
- `rust_cheat_sheet_a4.pdf` — quick reference

## Example Prompts

- "Implement a state machine for a payment flow using enums"
- "Write an async parser that returns Result, not panic"
- "Choose between Arc<Mutex> and channels for this worker pool"

## License

MIT — use freely for your Claude skills and projects.
