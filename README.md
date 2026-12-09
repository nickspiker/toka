# Toka

<div align="center">
  <h3>Capability-Bounded Stack VM for Secure Distributed Computing</h3>
</div>

**Status:** v0.0.2 - WASM Portal Working

## Overview

Toka is a stack-based virtual machine designed for executing signed, capability-bounded bytecode in distributed systems. It provides deterministic execution, cryptographic verification, and zero platform-specific behavior.

**Key Features:**
- **Spirix-Native Arithmetic** - Two's complement floating point (no IEEE-754)
- **Content-Addressed Functions** - BLAKE3 hash-based deduplication and jumps
- **Capability-Based Security** - Fine-grained permission system
- **Cryptographic Verification** - BLAKE3 provenance (hp), integrity (hb), ed25519 signatures
- **Deterministic Execution** - Same bytecode, same results, everywhere
- **VSF Bytecode** - Compact, self-describing binary format
- **Handle-Only Memory** - No pointers, no buffer overflows
- **RU Graphics** - Resolution-independent Relative Units (harmonic mean scaling)

**Currently Working (v0.0.2):**
- ✅ Core VM with stack operations, locals, arithmetic, comparison, bitwise logic
- ✅ VSF bytecode parsing and execution (the stack holds VSF values as they are)
- ✅ BLAKE3 content-addressed function calls and jumps
- ✅ Capsules: build, load, verify (ed25519 signature when signed, BLAKE3 `hb` when not)
- ✅ Scene graph rendering of VSF `ro*` objects (`ron` nodes, `rob` boxes, `roe` ellipses) with RU coordinates
- ✅ Text, lines, tables, images, buttons and text inputs
- ✅ Drawing thru the [fluor](https://github.com/nickspiker/fluor) compositor, front to back
- ✅ WASM portal in Chrome (localhost:8000)
- ✅ Panic hook and debug logging

**Design, not built yet:** the capability system (the handle opcodes are defined, the VM does not execute them, and `toka::capability` is an empty module), the native GPU path, and the opcodes marked as defined only under [Instruction Set](#instruction-set).

## Architecture

### Execution Model

Toka is a **stack machine** with:
- **Value Stack** - All operands pushed/popped from stack
- **Local Variables** - Function-local storage slots
- **Handles** - Capability-checked references to resources
- **No Linear Memory** - Eliminates entire classes of vulnerabilities

### Data Flow

```
VSF Capsule (signed bytecode)
  ↓ Verify VSF
  ↓ Verify ed25519 signature
  ↓ Parse bytecode
  ↓ Grant declared capabilities
Toka VM Execution
  ↓ Stack operations
  ↓ Spirix arithmetic
  ↓ Capability-checked I/O
Canvas Rendering (viewport coords)
  ↓ Browser: Canvas 2D API
  ↓ Native: Spirix GPU kernels
Pixels on Screen
```

### Capsule Structure

A **capsule** is an immutable, signed executable bundle:

```
VSF File:
<
  z3◖6◗ Version
  y3◖5◗ Backward compat
  eu◖timestamp◗ Created
  hp3◖31◗ BLAKE3 hash ◖32 bytes◗
  ge◖signature◗ Ed25519 signature (when signed; an unsigned capsule carries the hb rolling hash)
  n3◖sections◗ Section count
>

[toka
  (main:{ps}s44◖2◗{ps}s44◖3◗{ad}{hl})
]
```

`CapsuleBuilder` writes one section, `toka`, with one field, `main`, holding the opcodes and their values. `Capsule::load` reads it back and `Capsule::verify` checks the signature of a signed capsule or the `hb` hash of an unsigned one.

**Security Model:**
1. Bytecode content-addressed by BLAKE3 hash
2. ed25519 signature proves authorship (when the capsule is signed)
3. Capabilities declared explicitly (design, not built yet)
4. Verification happens once on load
5. Execution cannot escape capability bounds (design, not built yet)

### Content-Addressed Control Flow

**"If you know the hash, you can call it."**

Functions are identified by BLAKE3 hash of their bytecode, enabling:

**Deduplication:**
- Multiple copies of identical functions → single hash → one execution path
- Automatic code reuse without explicit sharing
- Capsules only store unique function bodies

**Hash-Based Jumps:**
```rust
// VM maintains function_map: HashMap<[u8; 32], usize>
// The host names a function's entry point by its hash:
vm.register_function(hash, ip);

// Call by hash: push the 32-byte BLAKE3 hash (hb), then call
{ps}hb3{31}{hash_bytes}{cn}  // Call function at hash address
```

`{jm}` and `{ji}` take their target the same way: a hash on the stack. `{ji}` pops the target, then a `u0` condition, which is what the comparison opcodes push.

**Benefits:**
- **No duplication overhead** - common functions shared automatically
- **Content-based addressing** - functions addressed by what they are, not where
- **Immutable by design** - hash changes if code changes
- **Cryptographically secure** - BLAKE3 collision-resistant (2^128 security)

**Use cases:**
- Shared standard library (math, string ops, crypto)
- Plugin systems (hash identifies compatible interface)
- Distributed computation (send hash instead of code)

## Type System

### Value Types

Toka supports these stack value types:

| Type | Description | Size | Range |
|------|-------------|------|-------|
| `s44` | Spirix F4E4 (default numeric) | 32-bit | ±2^±32768, 65K fraction values |
| `s53` | Spirix F5E3 (extended precision) | 40-bit | ±2^±128, 4B fraction values |
| `u3-u7` | Unsigned integers | 8-256 bit | 0 to 2^(2^N)-1 |
| `i3-i7` | Signed integers | 8-256 bit | -2^(2^N-1) to 2^(2^N-1)-1 |
| `a` | ASCII string | Variable | Metadata, names |
| `x` | Huffman text (Unicode) | Variable | Compressed strings |
| `rc*`, `ra`, `rt`, `rh`, `rw` | VSF colour | Variable | Named colours, colours with alpha |
| `ro*` | VSF renderable object | Variable | `ron` node, `rob` box, `roe` ellipse |
| `u0` | Boolean | 1 bit | true/false |
| `Handle` | Capability reference | 64-bit | Opaque ID |

**No IEEE-754 floats.** Spirix provides deterministic, platform-independent arithmetic without IEEE edge cases (±0, NaN fingerprinting, denormal branches).

**No `usize`/`isize`.** Explicit integer sizes (u3-u7) ensure same bytecode produces identical results on 16/32/64-bit platforms.

### Why Spirix S44?

**S44 (ScalarF4E4)** = 16-bit fraction + 16-bit exponent = 32 bits total

**Advantages:**
- **Single-load aligned** - 32-bit reads, cache-friendly
- **Precision** - 65,536 distinct fraction values (perfect for viewport coords)
- **Dynamic range** - ±2^±32768 (tiny to cosmic)
- **Deterministic** - Same operations, same bit patterns, everywhere
- **GPU-native** - Hardware Spirix units use F4E4 as primary format
- **Compact** - 44% smaller than f64, faster than IEEE f32 in practice

**No IEEE nonsense:**
```rust
// IEEE f32 edge cases that waste cycles:
-0.0 == 0.0  // true, but different bit patterns
NaN != NaN   // breaks transitivity
0.1 + 0.2 != 0.3  // rounding errors

// Spirix S44 is clean:
Zero is Zero (one bit pattern)
Undefined states are deterministic ([℘ ⬇/⬇] always same bits)
Math that works like math (a × b = 0 iff a = 0 or b = 0)
```

## Instruction Set

### Bytecode Format

**Opcodes:** Two lowercase ASCII characters in braces
**Operands:** VSF-encoded values with ◖◗ notation

```
{op}              → Opcode with no operands (4 bytes)
{op}type◖value◗   → Opcode with VSF operand (variable length)

Example:
{ps}s44◖0.5◗      → Push S44 scalar (0.5)
{ad}              → Add top two stack values
{hl}              → Halt execution
```

### Instruction Categories

Every opcode below is defined in `src/opcode.rs`, and most have a builder method of the same two letters (see [BUILDER.md](BUILDER.md)). The VM executes the ones listed first in each group; the ones after "defined only" parse, and the VM answers them with "Opcode not yet implemented".

**Stack Manipulation**
```
{ps} value    - Push the VSF value that follows
{pp}          - Pop (discard top)
{dp}          - Duplicate top value
{sw}          - Swap top two values
defined only: {dn} dup at depth N, {rt} rotate
```

**Local Variables**
```
{la} count    - Allocate N local slots
{lg} index    - Push local[index] to stack
{ls} index    - Pop stack to local[index]
{lt} index    - Copy top to local[index] without popping
```

**Arithmetic (all Spirix)**
```
{ad}          - Add (pop b, a; push a + b)
{sb}          - Subtract (pop b, a; push a - b)
{ml}          - Multiply (pop b, a; push a * b)
{dv}          - Divide (pop b, a; push a / b)
{md}          - Modulo (pop b, a; push a % b)
{ng}          - Negate (pop a; push -a)
defined only: {rc} recip, {ab} abs, {sq} sqrt, {pw} pow, {mn} min, {mx} max, {cm} clamp,
              {fl} floor, {cl} ceil, {rn} round, {fa} frac, {lp} lerp,
              {sn} sin, {cs} cos, {tn} tan, {is} asin, {ic} acos, {ia} atan, {a2} atan2
```

**Comparison and Bitwise**
```
{eq} {ne} {lo} {le} {gt} {ge}  - Pop b, a; push u0 (a == b, a != b, a < b, a ≤ b, a > b, a ≥ b)
{an} {or} {xr} {nt}            - Bitwise AND, OR, XOR, NOT
```

**Scene Graph and Drawing (RU coordinates)**
```
{cr}          - Clear canvas (pop: colour)
{kw}          - Build a moving node, a ron (pop: children ron, rotate in turns, translate c44)
{kb}          - Build a box, an rob (pop: children ron, fill colour, size c44, centre c44)
{kc}          - Build a circle, an roe (pop: fill colour, radius, centre c44)
{rl}          - Render (pop: an ro* object)
{dt}          - Draw text (pop: colour, text, size, pos c44, font bytes; optional settings tags on top)
{dl}          - Draw line (pop: colour, end c44, start c44; optional settings tags on top)
{tb}          - Draw table (pop: colour, size, pos c44, font bytes; settings tags on top)
{di}          - Draw image (pop: size c44, pos c44, key). An unknown key becomes a pending request for the host
```

**Viewport State and Widgets**
```
{sx} {sy}     - Push scroll offset X, Y (RU)
{ox} {oy}     - Push pointer X, Y (RU)
{cw} {ch}     - Push canvas width, height (RU)
{ar}          - Push aspect ratio (width / height)
{bt}          - Button (pop: id, colour, label, size c44, pos c44, font; push clicked)
{ti}          - Text input (pop: id, colour, placeholder, size c44, pos c44, font; push text)
{ac}          - Action (pop: url, condition; queue the url for the host if the condition is not zero)
{sc}          - String concat (pop b, a; push a + b)
```

**Control Flow**
```
{cn}          - Call (pop: hb hash of a registered function)
{re}          - Return
{rv}          - Return a value (pop value, return, push it back)
{jm}          - Jump (pop: hb hash)
{ji}          - Jump if (pop: hb hash, then u0 condition)
{gd}          - Guard (pop condition; halt with an error if zero)
{hl}          - Halt execution
defined only: {np} no operation
```

**Debug**
```
{db}          - Debug print (pop value, print to console)
defined only: {ds} debug stack
```

**Defined only, whole groups:** type conversion (`{ty}`, `{ts}`, `{tu}`, `{tx}`), arrays (`{aw}`, `{al}`, `{ag}`, `{ae}`, `{ap}`, `{ao}`), string length and slice (`{sl}`, `{ss}`), handles (`{hr}`, `{hw}`, `{hc}`, `{hq}`), random numbers (`{rd}`, `{rg}`, `{rr}`), BLAKE3 (`{bh}`).

See [OPCODES.md](OPCODES.md) for the full list.

### Example Bytecode

**Draw red circle:**
```
{ps}rck              # Push black
{cr}                 # Clear canvas
{ps}c44◖0, 0◗        # Push centre
{ps}s44◖0.5◗         # Push radius
{ps}rcr              # Push red
{kc}                 # Build the circle (an roe)
{rl}                 # Render it
{hl}                 # Halt
```

**Add two numbers:**
```
{ps}s44◖100.0◗       # Push 100
{ps}s44◖42.0◗        # Push 42
{ad}                 # Add (result: 142)
{db}                 # Debug print
{hl}                 # Halt
```

**Locals:**
```
{la}u3◖2◗            # Allocate 2 locals (a, sum)
{ps}s44◖100◗{ls}u3◖0◗  # local[0] = 100
{lg}u3◖0◗            # Push a
{ps}s44◖42◗          # Push 42
{ad}                 # a + 42
{lt}u3◖1◗            # local[1] = 142, the value stays on the stack
{db}                 # Print it
{hl}                 # Halt
```

## RU Graphics (Relative Units)

All drawing uses **Relative Units** - a resolution-independent coordinate system based on harmonic mean:

**Core Concept:**
```rust
span = 2wh / (w+h)  // Harmonic mean of width and height
1 RU = span pixels  // Base unit scales smoothly thru aspect ratios
ru_multiplier       // User zoom (default 1, range 0.125-8)
```

**Coordinate System:**
```
            -Y
             ↑
             │
-X ←─────(0,0)─────→ +X  (center of canvas)
             │
             ↓
            +Y

On a square canvas 1 RU is the side: half an RU from center reaches an edge
```

**Examples:**
```rust
// 800×600 canvas:
span = 2×800×600 / (800+600) = 686 pixels

// 1920×1080 canvas:
span = 2×1920×1080 / (1920+1080) = 1382 pixels

// Drawing a circle at center with radius 0.5 RU:
{ps}c44{0, 0}  // centre = (0, 0)
{ps}s44{0.5}   // radius = 0.5 RU
{ps}rcb        // colour = blue
{kc}{rl}       // build the circle, render it
```

**Benefits:**
- **Aspect-ratio aware** - Layout adapts naturally to screen shape
- **User scalable** - Change `ru` multiplier to zoom entire UI
- **Pixel-perfect when needed** - Use pixel coords for exact placement
- **Same bytecode, any resolution** - Phone to 4K to projector

**Color Format:**
- Colours on the stack are VSF colour types: the named `rc*` constants (`rck`, `rcw`, `rcr`, `rcb`, ...) and the types that carry alpha (`ra`, `rt`, `rh`, `rw`)
- The canvas is fluor's α + darkness buffer, composited front to back; `Canvas::to_rgba_bytes` turns it into visible RGBA for the host

## Capability System

### Handle-Based I/O

**Design, not built yet.** The handle opcodes (`{hr}`, `{hw}`, `{hc}`, `{hq}`) are defined, the VM does not execute them, and capsules carry no capability section today.

All external resources accessed via **handles** (opaque u64 IDs):

```rust
// Capability declaration in capsule metadata:
[capabilities
  (canvas_draw:true)
  (file_read:false)
  (network_access:false)
]

// Runtime checks:
{hr}u4◖canvas_handle◗   // handle_read - checks canvas_draw capability
{hw}u4◖file_handle◗     // handle_write - DENIED (file_write not granted)
```

**Handle types:**
- `canvas` - Drawing operations
- `file` - File I/O (read/write)
- `network` - Photon transport
- `buffer` - Memory allocation
- `font` - Font loading

**Security properties:**
- Capabilities granted at capsule load (based on signature/hash)
- Cannot be escalated at runtime
- Handle operations fail if capability not granted
- No raw pointers - impossible to bypass

### No Linear Memory

Toka has **no linear memory model**. Only handles.

**This eliminates:**
- Buffer overflows
- Use-after-free
- Double-free
- Null pointer dereferences
- Memory corruption attacks

**Storage options:**
- Stack (automatic, bounded)
- Locals (function-scoped)
- Handles (capability-checked)

## Platform Support

### v0.0 - Portal (WASM)

**Target:** Browser WASM (Chrome, Firefox, Safari)

**Features:**
- VSF bytecode parsing
- Spirix S44 arithmetic (CPU, no GPU)
- Software rendering thru fluor into an RGBA buffer the page puts on a canvas
- Stack VM execution
- Capsule load and verify, handle resolution
- Mouse and key events, scroll, zoom, fetch of the images a capsule asks for

**Build:**
```bash
wasm-pack build --target web --out-dir www/pkg
```

**Usage:**
```javascript
import init, { TokaVM, load_capsule } from './pkg/toka.js';

await init();
const canvas = document.getElementById('canvas');
const capsule = new Uint8Array([/* VSF capsule */]);
const bytecode = load_capsule(capsule);  // verifies, returns the bytecode
const vm = new TokaVM(bytecode, canvas.width, canvas.height);

// Run to completion, 256 instructions at a time, then show the pixels
while (vm.run(256)) {}
const rgba = new Uint8ClampedArray(vm.get_canvas_rgba());
canvas.getContext('2d').putImageData(new ImageData(rgba, vm.width(), vm.height()), 0, 0);
```

### v0.x+ - Nautilus (Native)

**Target:** Native browser with GPU stack

**Features:**
- Hardware Spirix GPU kernels (HIP/CUDA)
- Direct frame buffer access
- Zero-copy rendering
- Full capability enforcement
- FGTW network integration
- Photon transport

**Performance:**
- S44 operations → GPU ALU (single cycle)
- Viewport coords → GPU transform (parallel)
- Canvas ops → Frame buffer (DMA)

**No IEEE-754 anywhere in the pipeline.**

## Development

### Project Structure

```
toka/
├── src/
│   ├── lib.rs          # Public API, WASM bindings (TokaVM)
│   ├── builder.rs      # Rust DSL for bytecode generation
│   ├── opcode.rs       # Opcode definitions
│   ├── capsule.rs      # Capsule build, load, verify
│   ├── vm.rs           # VM executor (`runtime` feature)
│   ├── renderer.rs     # VSF ro* objects to the canvas (`runtime` feature)
│   ├── drawing/        # Canvas over fluor, RU coordinates (`runtime` feature)
│   ├── value.rs        # Value type (not compiled; the stack holds VSF values)
│   └── bytecode.rs     # Instruction parser (not compiled; the VM parses as it steps)
├── examples/
│   ├── box.rs          # Scene graph: a circle and a box in a moving node
│   ├── fgtw.rs         # The fgtw portal capsule
│   ├── table_test.rs   # Tables
│   ├── text_align.rs   # Text alignment
│   └── text_test.rs    # Text
├── www/                # The browser portal (index.html, app.js)
├── Cargo.toml
├── OPCODES.md          # Full opcode reference
├── BUILDER.md          # Rust builder API documentation
├── DEVELOPMENT.md      # Build scripts and workflow
├── SUMMARY.md          # v0.0.0 implementation summary
└── README.md           # This file
```

### Dependencies

```toml
[dependencies]
toka = "0.0.3"
```

Toka builds on [vsf](https://github.com/nickspiker/vsf) (serialization), [spirix](https://github.com/nickspiker/spirix) (arithmetic), [ihi](https://github.com/nickspiker/ihi) (handles) and, under the `runtime` feature, [fluor](https://github.com/nickspiker/fluor) (drawing and text) and fontdue-spirix (fonts). A checkout builds against sibling checkouts of them (`../vsf`, `../spirix`, `../ihi`, `../fluor`, `../fontdue-spirix`).

**Features:**
- `runtime` (default) - the VM, the renderer and the canvas. Without it the crate is the builder, the opcodes and the capsule format alone:
  ```toml
  toka = { version = "0.0.3", default-features = false }
  ```
- `console_error_panic_hook` (default) - panic messages in the browser console on WASM

### Build Commands

```bash
# Native build
cargo build --release
cargo run

# WASM build
wasm-pack build --target web --out-dir www/pkg

# Test
cargo test

# Build the box capsule and serve the portal on http://localhost:8000
./build.sh
```

See [DEVELOPMENT.md](DEVELOPMENT.md) for the scripts.

### Testing Strategy

**Unit Tests:**
- Stack operations (push, pop, dup, swap)
- Instruction decoding
- Value type conversions
- Spirix arithmetic edge cases

**Integration Tests:**
- Native CLI runner with sample bytecode
- Verify stdout matches expected canvas ops
- Round-trip VSF encoding/decoding

**WASM Tests:**
- Visual verification in browser
- Known bytecode → expected shapes/colours
- Performance benchmarks

## Writing Toka Programs

### Rust Builder (Type-Safe DSL)

Toka provides a **chainable Rust API** for building bytecode programs with compile-time safety:

```rust
use toka::builder::Program;
use toka::vm::VM;

// Compute 2 + 3 = 5
let bytecode = Program::new()
    .ps_s44(2)  // push 2 → [2]
    .ps_s44(3)  // push 3 → [2, 3]
    .ad()       // add → [5]
    .hl()       // halt
    .build();

// The canvas size is the pixel buffer's; RU maps coordinates to it
let mut vm = VM::with_canvas(bytecode, 800, 600);
vm.run().unwrap();
// vm.peek() is the s44 5
```

**Method names use two-letter mnemonics matching opcodes:**
- `.ps()` = push (`.ps_s44()`, `.ps_c44()`, `.ps_u32()`, `.ps_str()`, `.ps_bytes()` encode the value for you)
- `.ad()` = add
- `.cr()` = clear canvas
- `.rl()` = render
- `.hl()` = halt

**Benefits:**
- ✅ **Compile-time safety** - Rust catches errors before running
- ✅ **Zero overhead** - Direct bytecode emission, no parsing
- ✅ **IDE support** - Autocomplete, documentation, refactoring
- ✅ **Composable** - Build helper functions for common patterns
- ✅ **Type-safe** - VSF encoding handled automatically

See [BUILDER.md](BUILDER.md) for complete API documentation.

### Example: Drawing

```rust
use spirix::{CircleF4E4, ScalarF4E4};
use toka::builder::{filled_circle, Program};
use toka::capsule::CapsuleBuilder;
use vsf::types::VsfType;

// A red circle at the centre, radius 0.5 RU: a VSF roe
let circle = filled_circle(CircleF4E4::from((0, 0)), ScalarF4E4::from(0.5), VsfType::rcr);

let bytecode = Program::new()
    .ps(&VsfType::rck.flatten())  // black
    .cr()                         // clear canvas
    .ps(&circle.flatten())        // the circle
    .rl()                         // render it
    .hl()                         // halt
    .build();

// Wrap it as a capsule: a complete VSF file
let capsule = CapsuleBuilder::new(bytecode).build()?;
```

### Run Examples

```bash
cargo run --example box
cargo test --lib builder
```

The examples write their capsules under `www/capsules/` and read a font from the path at the top of each file.

## Comparison with Other VMs

| Feature | WASM | JVM | Toka |
|---------|------|-----|------|
| Arithmetic | IEEE-754 f32/f64 | IEEE-754 float/double | Spirix S44 (deterministic) |
| Memory Model | Linear memory | Garbage collected heap | Handle-only (no pointers) |
| Security | Sandboxed | Security manager | Capability-based |
| Verification | SHA-256 (optional) | JAR signing (optional) | BLAKE3 always, ed25519 when signed |
| Determinism | Platform-dependent NaNs | GC timing varies | Fully deterministic |
| Graphics | WebGL/Canvas via JS | Java2D/JavaFX | Native viewport coords |
| Size overhead | Moderate | Large (JVM runtime) | Minimal (VM + bytecode) |

## Design Philosophy

### Determinism First

**Same bytecode must produce identical results everywhere:**
- No platform-specific types (`usize`, `isize`)
- No IEEE-754 (NaN bit patterns vary by CPU)
- No timing dependencies (no GC pauses)
- No undefined behavior (all edge cases specified)

**Implications:**
- Capsule hash = content identity (reproducible builds)
- Signature verifies behavior (not just bits)
- No fingerprinting attacks (no platform leaks)

### Security Thru Simplicity

**Less mechanism = less attack surface:**
- No linear memory → no buffer overflows
- No pointers → no use-after-free
- No type coercion → no confusion attacks
- No dynamic loading → no code injection

**Capabilities instead of ACLs:**
- Unforgeable (cryptographic signatures)
- Delegatable (pass handle to other capsule)
- Revocable (handle invalidation)
- No ambient authority (must be explicitly granted)

### Performance Thru Design

**Not "fast despite safety" but "fast because of safety":**
- Spirix has fewer branches than IEEE (no denormal checks)
- Handles eliminate pointer aliasing (optimizer freedom)
- Stack machine is instruction cache-friendly
- VSF bytecode is compact (better I-cache utilization)
- GPU pipeline has no legacy IEEE baggage

## Roadmap

### v0.0.0 (Complete ✅) - Foundation

**Rust Builder DSL:**
- ✅ Complete builder API with 50+ opcodes
- ✅ Chainable methods (`.ps()`, `.ad()`, `.cr()`, etc.)
- ✅ VSF encoding for S44, u32, strings
- ✅ Type-safe bytecode generation
- ✅ Full API documentation ([BUILDER.md](BUILDER.md))

**VM Core:**
- ✅ Stack-based execution engine
- ✅ Spirix S44 arithmetic (ScalarF4E4)
- ✅ Basic opcodes (stack, arithmetic, comparison, logic)
- ✅ Canvas rendering

**Testing:**
- ✅ Unit tests (`cargo test`)
- ✅ VM integration tests
- ✅ Builder examples (`examples/`)

### v0.0.1 - VSF Integration

**VM Enhancements:**
- [x] VSF value decoder for `push` opcode
- [x] Drawing operations (boxes, circles and ellipses as VSF `ro*` objects)
- [ ] Jump/branch helpers with labels
- [x] Control flow (jm, ji opcodes, by hash)

**Builder Improvements:**
- [ ] Label system for readable jump targets
- [ ] Helper functions for common patterns
- [ ] `toka!` macro for terser syntax

**Testing:**
- [ ] Drawing tests with canvas verification
- [ ] Control flow integration tests
- [x] Example programs (shapes, text, tables)

### v0.1 - Expanded Instruction Set

**Arithmetic:**
- [ ] Trigonometry (sin, cos, tan, atan2)
- [ ] More math (floor, ceil, round, sqrt, power)
- [ ] Interpolation (lerp, smoothstep)
- [ ] Clamping and range operations

**Drawing:**
- [x] Text rendering (draw_text)
- [ ] Stroke operations (stroke_rect, stroke_circle)
- [x] Line drawing
- [ ] Advanced colour operations (interpolation)

**Control Flow:**
- [x] Function calls (call/return)
- [x] Local variables (allocate, load, store)
- [ ] Conditional execution

### v0.2 - Security & Verification

**Cryptography:**
- [x] BLAKE3 hash verification
- [x] ed25519 signature checking
- [x] VSF capsule format
- [x] Signed bytecode validation

**Capability System:**
- [ ] Capability declaration/enforcement
- [ ] Handle-based resource access
- [ ] Canvas capability
- [ ] File/network capability stubs

**Safety:**
- [ ] Stack depth limits
- [ ] Execution step limits
- [ ] Memory bounds checking

### v0.3 - Full Feature Set

**Advanced Types:**
- [ ] Arrays and collections
- [ ] String operations
- [ ] Memory buffers (via handles)
- [ ] Complex data structures

**Error Handling:**
- [ ] Try/catch opcodes
- [ ] Error value propagation
- [ ] Stack unwinding
- [ ] Debug introspection

**Module System:**
- [ ] Import/export declarations
- [ ] Multi-file programs
- [ ] Shared libraries
- [ ] Version compatibility

### v0.4 - AOT Compiler Pipeline

**Three-Stage Architecture:**

1. **Development (Runtime Checks):**
   - Builder API with full type checking
   - Runtime validation for safety
   - Fast iteration cycle
   - Excellent error messages

2. **Distribution (VSF Bytecode):**
   - Portable capsule format
   - Cryptographic signatures
   - Platform-independent
   - Same bytecode everywhere

3. **Production (Native Compilation):**
   - AOT compile VSF → native code
   - Type safety proved at compile time
   - Zero runtime checks (stripped)
   - Maximum performance

**Compiler Features:**
- [ ] VSF → native code generator
- [ ] Type inference and checking
- [ ] Dead code elimination
- [ ] Constant propagation
- [ ] Inlining and optimization
- [ ] Native binary output

**Performance:**
- Development: ~100-500M ops/sec (interpreted)
- Production: ~5-10B ops/sec (native compiled)
- 10-20× speedup over interpreted mode

### v0.5 - WASM Target

**Browser Integration:**
- [ ] wasm-pack build support
- [x] JavaScript bindings
- [ ] Canvas 2D API integration
- [ ] HTML5 Canvas rendering
- [ ] Browser performance optimization

**WASM Features:**
- [x] Spirix arithmetic in WASM
- [x] VSF bytecode loading
- [ ] Frame-rate animation support
- [x] Input event handling

### v0.x+ - Nautilus Integration

**Native Browser:**
- [ ] Spirix GPU backend (HIP/CUDA kernels)
- [ ] Hardware S44 acceleration
- [ ] Direct frame buffer access
- [ ] Zero-copy rendering

**Distributed Computing:**
- [ ] FGTW network integration
- [ ] Photon transport protocol
- [ ] P2P capsule distribution
- [ ] Hardware capability enforcement

**Performance:**
- S44 operations → GPU ALU (single cycle)
- Viewport coords → GPU transform (parallel)
- Canvas ops → Frame buffer (DMA)
- No IEEE-754 anywhere in pipeline

## Related Projects

- **VSF** - Versatile Storage Format (bytecode encoding)
- **Spirix** - Two's complement floating point arithmetic
- **TOKEN** - Cryptographic identity system
- **FGTW** - 42-node Byzantine consensus network
- **Photon** - P2P transport protocol
- **Nautilus** - Native browser/compositor

## License

Dual-licensed under MIT or Apache-2.0, at your option.

Hardware implementation rights reserved - contact for licensing.

## Author

Nick Spiker <nick@verichrome.cc>

## Acknowledgments

- RISC-V for instruction set design principles
- WASM for capability-based security model
- Spirix for deterministic arithmetic foundation
- The realization that IEEE-754 is actually slower in practice

---

**Status:** v0.0.2. The VM, the scene graph renderer, text, tables, widgets and the WASM portal work; the capability system is design.

**Contribute:** Issues and PRs welcome at https://github.com/nickspiker/toka
