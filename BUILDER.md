# Toka Bytecode Builder

Type-safe Rust DSL for building Toka programs with compile-time checking.

## Overview

The builder provides a chainable API where each method corresponds to a Toka opcode. Method names use the same two-letter mnemonics as the bytecode (e.g., `.ps()` for `push`, `.ad()` for `add`).

## Quick Example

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

let mut vm = VM::with_canvas(bytecode, 800, 600);
vm.run().unwrap();
```

## Method Reference

Methods marked * emit an opcode the VM does not execute yet (it answers "Opcode not yet implemented").

### Push Values
- `.ps(vsf_bytes)` - push any VSF value, already flattened
- `.ps_s44(value)` - push S44 scalar
- `.ps_c44(re, im)` - push C44 circle (a position, a size)
- `.ps_u32(value)` - push unsigned integer (VSF `u`)
- `.ps_str(text)` - push ASCII string (VSF `a`); panics if the text is not ASCII
- `.ps_bytes(bytes)` - push raw bytes (a font file)

### Stack Operations
- `.pp()` - pop
- `.dp()` - duplicate top
- `.sw()` - swap top two
- `.dn(count)` * - duplicate N
- `.rt(count)` * - rotate N

### Local Variables
- `.la(count)` - allocate N locals
- `.lg(index)` - get local
- `.ls(index)` - set local
- `.lt(index)` - tee local (set without popping)

### Arithmetic
- `.ad()` - add
- `.sb()` - subtract
- `.ml()` - multiply
- `.dv()` - divide
- `.md()` - modulo
- `.ng()` - negate
- `.rc()` * `.ab()` * `.sq()` * `.pw()` * `.mn()` * `.mx()` * `.cm()` * - reciprocal, absolute value, square root, power, min, max, clamp
- `.fl()` * `.cl()` * `.rn()` * `.fa()` * `.lp()` * - floor, ceiling, round, fractional part, lerp
- `.sn()` * `.cs()` * `.tn()` * `.is()` * `.ic()` * `.ia()` * `.at()` * - sin, cos, tan, asin, acos, atan, atan2

### Comparison (push a `u0`)
- `.eq()` - equal
- `.ne()` - not equal
- `.lo()` - less than (lt)
- `.le()` - less than or equal
- `.gt()` - greater than
- `.ge()` - greater than or equal

### Bitwise
- `.an()` - AND
- `.or()` - OR
- `.xor()` - XOR
- `.nt()` - NOT

### Type Conversion
- `.ty()` * `.ts()` * `.tu()` * `.tx()` * - typeof, to S44, to unsigned, to string

### Scene Graph and Drawing
- `.cr()` - clear canvas (pops a colour)
- `.kw()` - build a moving node (`ron`) from children, rotate, translate
- `.kb()` - build a box (`rob`)
- `.kc()` - build a circle (`roe`)
- `.rl()` - render the `ro*` object on the stack
- `.dt()`, `.dt_center()`, `.dt_left()`, `.dt_right()`, `.dt_wrap(width)`, `.dt_wrap_align(width, align)`, `.dt_leading(leading)` - draw text
- `.dl()`, `.dl_weight(weight)`, `.dl_pixel()`, `.dl_round(weight)` - draw line
- `.draw_table(...)`, `.draw_table_responsive(...)`, `.draw_table_responsive_padded(...)`, `.draw_table_widget(...)`, `.draw_table_responsive_widget(...)`, `.draw_table_responsive_widget_padded(...)`, `.draw_table_mixed(...)` - draw a table; `.tb()` is the raw opcode
- `toka::builder::filled_box(centre, size, colour)` and `filled_circle(centre, radius, colour)` - free functions that make an `rob` and an `roe` to push with `.ps(&object.flatten())`
- `GridMaskBuilder` - which border segments of a table to draw

### Viewport State
- `.sx()`, `.sy()` - scroll offset (RU)
- `.ox()`, `.oy()` - pointer position (RU)
- `.cw()`, `.ch()` - canvas width, height (RU)
- `.ar()` - aspect ratio
- `.tm()` - the time the host set

### Widgets
- `.bt()`, `.draw_button(...)`, `.draw_action_button(...)` - button
- `.ti()`, `.draw_text_input(...)` - text input
- `.cell_button(...)`, `.cell_action_button(...)`, `.cell_button_coloured(...)`, `.cell_action_button_coloured(...)`, `.cell_text_input(...)` - widgets inside a table cell
- `.ac()` - action: queue a URL for the host when a condition is not zero
- `.sc()` - string concat

### Control Flow
- `.hl()` - halt
- `.gd()` - guard: halt with an error if the popped condition is zero
- `.re()` - return
- `.rv()` - return a value
- `.cn(offset)`, `.jm(offset)`, `.ji(offset)` - call, jump, jump if (see Current Limitations)

### Debug
- `.db()` - debug print
- `.ds()` * - debug stack
- `.np()` * - no operation

## Benefits

1. **Type Safety**: Rust compiler catches errors at compile time
2. **Readable**: Method names match opcodes, easy to verify against bytecode
3. **IDE Support**: Autocomplete, documentation, refactoring all work
4. **Zero Overhead**: Direct bytecode emission, no runtime parsing
5. **Composable**: Build helper functions for common patterns

## Example: Colour Helper

```rust
use toka::builder::Program;
use vsf::types::VsfType;

fn clear_to(colour: VsfType) -> Program {
    Program::new()
        .ps(&colour.flatten())  // a VSF colour
        .cr()                   // clear canvas
}

// Use it
let bytecode = clear_to(VsfType::rck)  // black
    .ps_c44(0, 0)                      // centre
    .ps_s44(0.5)                       // radius
    .ps(&VsfType::rcr.flatten())       // red
    .kc()                              // build the circle
    .rl()                              // render it
    .hl()                              // halt
    .build();
```

## Mnemonic Reference

The two-letter mnemonics follow consistent patterns:

| Pattern | Examples |
|---------|----------|
| `p*` - push/pop | `ps` (push), `pp` (pop) |
| `*d` - operations | `ad` (add), `md` (modulo) |
| `l*` - locals/lerp | `la` (alloc), `lg` (get), `lp` (lerp) |
| `k*` - build | `kw` (node), `kb` (box), `kc` (circle) |
| `d*` - draw/dup | `dt` (text), `dl` (line), `dp` (dup) |
| `s*` - scroll/stack | `sx` (scroll x), `sw` (swap) |

See [OPCODES.md](OPCODES.md) for the complete opcode reference.

## Current Limitations

`.cn(offset)`, `.jm(offset)` and `.ji(offset)` write an offset after the opcode, but the VM takes a call or jump target as a BLAKE3 hash (`hb`) on the stack, registered by the host with `VM::register_function`, and does not read the offset. Labels and symbolic names are not built yet.

The methods marked * above emit valid bytecode that the VM does not execute yet.

## Running Examples

```bash
cargo run --example box
cargo test --lib builder
```
