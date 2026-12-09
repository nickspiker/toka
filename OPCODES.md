# Toka Instruction Set (v0.0)

**Primary numeric type:** S44 (Spirix Scalar<i16, i16> - 32-bit, 16-bit fraction + 16-bit exponent)

Every opcode is a VSF `{ab}` block of two lowercase letters; the source of truth is `src/opcode.rs`. Lines marked * are defined and parsed, and the VM answers them with "Opcode not yet implemented".

## Stack Manipulation
```
ps  push <value>     - Push VSF-encoded constant to stack
pp  pop              - Discard top of stack
dp  dup              - Duplicate top value
dn  dup_n <depth>    - Duplicate value at depth N *
sw  swap             - Swap top two values
rt  rotate           - Rotate top three (a b c → b c a) *
```

## Local Variables
```
la  local_alloc <n>  - Allocate N local variable slots
lg  local_get <id>   - Push local[id] to stack
ls  local_set <id>   - Pop stack to local[id]
lt  local_tee <id>   - Copy top to local[id] without popping
```

## Arithmetic (Spirix S44)
```
ad  add              - Pop b, a; push a + b
sb  sub              - Pop b, a; push a - b
ml  mul              - Pop b, a; push a * b
dv  div              - Pop b, a; push a / b
rc  recip            - Pop a; push 1/a (faster than div) *
md  mod              - Pop b, a; push a % b
ng  neg              - Pop a; push -a
ab  abs              - Pop a; push |a| *
sq  sqrt             - Pop a; push √a *
pw  pow              - Pop exp, base; push base^exp *
mn  min              - Pop b, a; push min(a, b) *
mx  max              - Pop b, a; push max(a, b) *
cm  clamp            - Pop max, min, value; push clamped value *
fl  floor            - Pop a; push ⌊a⌋ *
cl  ceil             - Pop a; push ⌈a⌉ *
rn  round            - Pop a; push round(a) *
fa  frac             - Pop a; push fractional part *
lp  lerp             - Pop t, b, a; push a + t*(b-a) *
```

## Trigonometry
```
sn  sin              - Pop a; push sin(a) *
cs  cos              - Pop a; push cos(a) *
tn  tan              - Pop a; push tan(a) *
is  asin             - Pop a; push arcsin(a) *
ic  acos             - Pop a; push arccos(a) *
ia  atan             - Pop a; push arctan(a) *
a2  atan2            - Pop y, x; push atan2(y, x) *
```

## Comparison (pushes a u0)
```
eq  eq               - Pop b, a; push a == b
ne  ne               - Pop b, a; push a != b
lo  lt               - Pop b, a; push a < b
le  le               - Pop b, a; push a ≤ b
gt  gt               - Pop b, a; push a > b
ge  ge               - Pop b, a; push a ≥ b
```

## Bitwise
```
an  and              - Pop b, a; push a & b
or  or               - Pop b, a; push a | b
xr  xor              - Pop b, a; push a ^ b
nt  not              - Pop a; push ~a
```

## Type System (VSF types on stack)
```
ty  typeof           - Pop value; push type identifier as string (d-type) *
ts  to_s44           - Pop value; convert to s44, push result *
tu  to_u32           - Pop value; convert to u5 (u32), push result *
tx  to_string        - Pop value; convert to x (UTF-8 string), push result *
```

## Arrays
```
aw  array_new        - Pop count; create array with count elements from stack *
al  array_len        - Pop array; push length (S44) *
ag  array_get        - Pop index, array; push element *
ae  array_set        - Pop value, index, array; modify in place *
ap  array_push       - Pop value, array; append element *
ao  array_pop        - Pop array; push & remove last element *
```

## Strings
```
sc  string_concat    - Pop b, a; push a + b
sl  string_len       - Pop string; push byte length (S44) *
ss  string_slice     - Pop end, start, string; push substring *
```

## Handles (capability-bounded references)
```
hr  handle_read      - Pop handle; push referenced value *
hw  handle_write     - Pop value, handle; write to handle (if writable) *
hc  handle_call      - Pop args..., handle; invoke capability function *
hq  handle_query     - Pop handle; push metadata struct *
```

## Scene Graph Construction (RU coordinates)
```
kb  build_rob        - Pop children (ron), fill (colour), size (c44), pos (c44, centre); push a box
kc  build_roc        - Pop fill (colour), radius (s44), center (c44); push a circle (an roe)
kw  build_row        - Pop children (ron), rotate (s44, turns), translate (c44); push a node (ron)
kt  build_transform  - Answers "use build_row instead"
```

## Drawing (RU coordinates)
```
cr  clear_canvas     - Pop colour; clear canvas
rl  render_loom      - Pop an ro* object; render to canvas
dt  draw_text        - Pop colour, text, size (s44), pos (c44), font bytes [settings tags on top]
dl  draw_line        - Pop colour, end (c44), start (c44) [settings tags on top]
tb  draw_table       - Pop colour, size (s44), pos (c44), font bytes [settings tags on top]
di  draw_image       - Pop size (c44), pos (c44), key (string); blit the resource, or ask the host for it

Note: Colours are VSF colour types (rck, rcr, rcb, ..., ra, rt, rh, rw).
```

## Control Flow
```
cn  call             - Pop hb hash; call the function registered under it
re  return           - Return from function (no value)
rv  return_value     - Pop value; return it from function
jm  jump             - Pop hb hash; jump to it
ji  jump_if          - Pop hb hash, then u0 condition; jump if true
```

## Random Numbers
```
rd  random           - Push random S44 in [-1.0, 1.0] *
rg  random_gauss     - Push random S44 (Gaussian distribution) *
rr  random_range     - Pop max, min; push random S44 in [min, max] *
```

## Cryptography (capability-bounded)
```
bh  blake3           - Pop data; push 32-byte BLAKE3 hash *
```

## Time

No opcode. `tm` was a UNIX timestamp and was removed on 2026-12-08 with nothing in its place: the two letters are unassigned, the VM rejects them as an invalid opcode, and no other opcode moved.

## Viewport State
```
sx  scroll_x         - Push scroll offset X (in RU)
sy  scroll_y         - Push scroll offset Y (in RU)
ox  mouse_x          - Push mouse/pointer X position (in RU)
oy  mouse_y          - Push mouse/pointer Y position (in RU)
cw  canvas_w         - Push canvas width (in RU)
ch  canvas_h         - Push canvas height (in RU)
ar  aspect_ratio     - Push aspect ratio (width / height)
```

## Interactive Widgets
```
bt  button           - Pop id (u), colour, label, size (c44), pos (c44), font; push clicked
ti  text_input       - Pop id (u), colour, placeholder, size (c44), pos (c44), font; push text
ac  action           - Pop url (string), condition; if the condition is not zero, queue the url for the host
```

## Error Handling
```
gd  guard            - Pop condition; halt if zero
hl  halt             - Stop execution immediately
```

## Debug
```
db  debug_print      - Pop value; print to debug console
ds  debug_stack      - Print entire stack state *
np  nop              - No operation *
```

## Future Extensions (not v0)
```
# File I/O (capability-bounded)
file_read        - Pop path_handle; push file contents
file_write       - Pop data, path_handle; write to file

# Network (capability-bounded)
net_fetch        - Pop url; push response data

# Module System
import           - Pop capsule_hash; load and link module

# Concurrency
spawn            - Pop capsule_hash; spawn parallel execution
```
