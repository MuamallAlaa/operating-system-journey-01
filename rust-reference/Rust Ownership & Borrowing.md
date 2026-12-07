# Rust Ownership & Borrowing

## The Three Ownership Rules

1. Each value has exactly **one owner**
2. When the owner goes out of scope, the value is **dropped**
3. Ownership can be **moved** or **borrowed**

---

## Move vs Copy

When you assign or pass a value, Rust either **moves** or **copies** it.

### Move (Heap types: String, Vec, Box…)
Old variable becomes **invalid**.

```rust
let a = String::from("hello");
let b = a;          // a is MOVED into b
// println!("{}", a);  ← compile error! a is gone
```

### Copy (Stack types: i32, f64, bool, char…)
Both variables stay **valid**.

```rust
let x: i32 = 5;
let y = x;          // x is COPIED
println!("{} {}", x, y); // both work fine
```

> **Tip:** To keep both for heap types, use `a.clone()` for an explicit deep copy.

---

## Borrowing: References

A reference **borrows** a value without taking ownership.

| | Shared | Mutable |
|---|---|---|
| **Syntax** | `&T` | `&mut T` |
| **Can read?** | Yes | Yes |
| **Can write?** | No | Yes |
| **How many?** | Many at once | Only one |
| **Variable needs** | `let x` | `let mut x` |

```rust
fn print_len(s: &String) {   // borrows, doesn't own
    println!("{}", s.len());
}

let name = String::from("Rust");
print_len(&name);               // lend it out
println!("{}", name);           // still ours!
```

---

## The Borrowing Rule

At any time, you can have **either**:

- ✅ **Many `&T`** — any number of shared references
- ✅ **One `&mut T`** — exactly one mutable reference

❌ **Never both at the same time.**

```rust
let mut v = vec![1, 2, 3];
let r1 = &v;        // OK: shared
let r2 = &v;        // OK: another shared
// let r3 = &mut v; ← error! can't mix & and &mut

let r3 = &mut v;   // OK once r1, r2 are no longer used
```

---

## Passing to Functions

| Parameter | What happens | Caller keeps value? |
|---|---|---|
| `fn f(s: String)` | Takes ownership | No |
| `fn f(s: &String)` | Shared borrow | Yes |
| `fn f(s: &mut String)` | Mutable borrow | Yes (changed) |

```rust
fn take(s: String)       { } // s dropped at end
fn peek(s: &String)      { } // just looks
fn change(s: &mut String) { s.push_str("!"); }

let mut msg = String::from("hi");
peek(&msg);              // msg still valid
change(&mut msg);        // msg is now "hi!"
take(msg);               // msg moved, gone
```

---

## Lifetimes

A lifetime tells the compiler how long a reference is valid. Most are inferred. You write them when a function returns a reference and the compiler can't figure out which input it comes from.

```rust
// 'a says: the returned &str lives as long as both inputs
fn longer<'a>(a: &'a str, b: &'a str) -> &'a str {
    if a.len() > b.len() { a } else { b }
}
```

> **When do you need them?** Usually only when returning a reference from a function that takes two or more reference parameters. The compiler tells you when it needs help.

---

## Cheat Sheet

| Pattern | Code | Effect |
|---|---|---|
| Move | `let b = a;` | a gone |
| Clone | `let b = a.clone();` | deep copy, both live |
| Copy | `let y = x;` | auto for i32, bool… |
| Borrow | `let r = &a;` | read only |
| Mut borrow | `let r = &mut a;` | read + write |
| Return ownership | `fn f() -> String` | caller owns result |
