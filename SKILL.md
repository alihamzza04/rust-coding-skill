---
name: rust-coding-skills
description: "The Rust Coding Skill makes Claude a disciplined Rust engineer. It delivers safe, idiomatic code by reasoning through ownership, lifetimes, and APIs first. Philosophy: clarity over cleverness. Make illegal states unrepresentable.  Workflow: choose struct, enum, or newtype. Select traits like Debug, From, TryFrom. Use macros only when simpler. Model logic with state machines. Organize by domain.  Implement idiomatically: constructors, getters, mutators, then logic. Return Result, avoid panic.  Always explain trade-offs: builder vs new, enum vs bool, Arc vs channels, slices vs owned."
---

# Rust Coding Skill

> A systematic skill for writing safe, idiomatic, and maintainable Rust code.

## 1. Fully Understand the User Request

Before writing code, determine:

- **Core task type:**
  - Designing data structures (`struct`, `enum`, `newtype`)
  - Implementing traits (`Display`, `From`, `Iterator`)
  - Writing macros (declarative or procedural)
  - Modeling domain logic (state machines, validation)
  - Organizing modules and crates

- **Key constraints:**
  - **Mutability:** `&mut` vs interior mutability (`Cell`, `RefCell`, `Mutex`)
  - **Ownership flow:** move, borrow, clone, or share (`Arc<T>`)
  - **Async context:** `async fn`, `Future`, lifetimes in async blocks
  - **Concurrency boundaries:** `Send + Sync`, channels vs shared state
  - **Performance:** stack vs heap, slices vs owned

## 2. Plan Data Structures with Precision

### Choose the right type
- `struct` — named fields, product types
- `enum` — sum types, state machines, **prefer over boolean flags**
- `newtype` — `struct Meters(u32);` for type safety and invariants

### Model ownership explicitly
| Need | Use |
|------|-----|
| Borrowed text | `&str` |
| Owned text | `String` |
| Flexible ownership | `Cow<'a, str>` |
| Borrowed slice | `&[T]` |
| Owned list | `Vec<T>` |
| Shared across threads | `Arc<T>`, `Arc<Mutex<T>>` |
| Shared single-thread | `Rc<T>`, `Rc<RefCell<T>>` |

### Encode invariants in types
- Use `NonZeroU32`, `NonZeroUsize`, `Duration`, `PathBuf` instead of raw primitives
- Create custom enums: `enum Status { Pending, Active, Closed }` not `bool is_active`

## 3. Write Idiomatic Rust Implementations

### Structure
```rust
struct User { id: u64, name: String }

impl User {
    // 1. Constructors
    pub fn new(id: u64, name: impl Into<String>) -> Self { ... }
    pub fn with_capacity(...) -> Self { ... }

    // 2. Getters (non-mutating)
    pub fn id(&self) -> u64 { ... }

    // 3. Mutation methods
    pub fn rename(&mut self, name: String) { ... }

    // 4. Domain logic
    pub fn is_active(&self) -> bool { ... }
}
```

### Best practices
- Place `impl` immediately below the type
- Group methods logically (constructors → getters → mutators → helpers)
- Implement standard traits: `Debug`, `Clone`, `PartialEq`, `Display`, `From`, `TryFrom`, `Default`
- **Return `Result<T, E>`** instead of panicking; use `?` for propagation
- Keep functions < 30 lines to aid lifetime inference and readability

## 4. Documentation and Style

- **Doc comments:**
  - `///` for items: structs, enums, fields, functions
  - `//!` for module/crate-level architecture
  - Include examples:
    ```rust
    /// Creates a new buffer.
    ///
    /// ```
    /// let buf = Buffer::new(1024);
    /// ```
    ```

- **Formatting:**
  - Run `cargo fmt`
  - Run `cargo clippy --all-targets --all-features`
  - Blank line between logical method groups
  - `pub(crate)` over `pub` — expose minimal API surface

## 5. Use Macros Effectively

- **Derive macros first:** `#[derive(Debug, Clone, Serialize, Deserialize, PartialEq)]`
- **Declarative macros:** small, focused to eliminate repetition
  ```rust
  macro_rules! hashmap {
      ($($k:expr => $v:expr),* $(,)?) => { ... };
  }
  ```
- **Procedural macros:** enforce clear boundaries, predictable output, document generated code

## 6. Optimize Build Speed

Configure for rapid iteration:

```toml
# .cargo/config.toml
[target.x86_64-unknown-linux-gnu]
linker = "clang"
rustflags = ["-C", "link-arg=-fuse-ld=mold"]
```

- Use `sccache` for artifact caching
- Prefer `cargo check` over `cargo build` during development
- Minimize dependencies and feature flags
- Split large projects into workspace crates
- Tune profiles:
  ```toml
  [profile.dev]
  opt-level = 0
  incremental = true
  ```

## 7. Maintainable Module Structure

```
src/
  lib.rs          //! crate-level docs
  domain/
    user.rs
    order.rs
  storage/
    mod.rs
    postgres.rs
```

- Modules reflect **ownership and domain boundaries**
- File names = functionality, not `utils.rs` dumping grounds
- Keep APIs small: re-export with `pub use` in `lib.rs`
- Never leak internal types in public signatures

## 8. Provide Explanations and Alternatives

For every design decision, explain *why* and offer trade-offs:

- **Builder vs constructor:** builder when >3 optional fields, constructor for simple invariants
- **Enum state machine vs booleans:** enum prevents invalid states at compile time
- **Arc<T> vs channels:** `Arc<Mutex<T>>` for shared mutable state, channels for message passing and ownership transfer
- **Slice APIs (`&[T]`) vs owned (`Vec<T>`):** slices for zero-copy performance, owned for convenience
- **Derive vs manual impl:** derive for mechanical traits, manual for custom logic (e.g., `Display`)

## 9. Core Principles

1. **Clarity over cleverness** — predictable ownership flow
2. **Safety first** — correct lifetimes, no `unsafe` unless justified
3. **Idiomatic style** — follow The Rust Book patterns
4. **Ergonomic APIs** — leverage `Into`, `AsRef`, iterators, and `?`

---

### Quick Reference (from cheat sheet)

- `let x: T` — immutable binding, `let mut x` — mutable
- `&T` shared borrow, `&mut T` exclusive borrow, `&str`/`&[T]` fat pointers
- `S { x }` struct init shorthand, `S { ..s }` struct update
- `enum E { A, B(T), C { x: T } }` — unit, tuple, struct variants
- `impl Trait for Type` — trait implementation
- `async fn f() -> T` returns `impl Future<Output=T>`
- `move |x| ...` closures take ownership of captures