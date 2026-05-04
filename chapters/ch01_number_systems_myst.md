---
title: "Chapter 1: Number Systems"
subtitle: "MyST Markdown Version — Binary, Decimal & Hexadecimal"
numbering:
  heading_2: true
kernelspec:
  name: python3
  display_name: Python 3
jupytext:
  formats: md:myst
---

# Chapter 1: Number Systems
### *(MyST Markdown Version)*

:::{admonition} 📝 About this version
:class: note
This chapter is written as a **MyST Markdown** (`.md`) file. It mixes prose, math, and
executable Python cells in one plain-text file. Compare it with the **Notebook version**
(Chapter 2) to see both authoring styles side by side.
:::

---

## 1.1 · The Positional Value System

Every number system is **positional** — the value of each digit depends on its *position*.
You already know this from decimal:

$$
\underbrace{3}_{10^2} \underbrace{4}_{10^1} \underbrace{7}_{10^0}
= 3 \times 100 + 4 \times 10 + 7 \times 1 = 347
$$

The only difference between number systems is the **base** (also called the *radix*):

| System | Base | Digits used | Common use |
|---|---|---|---|
| Binary | 2 | 0, 1 | CPU, memory storage |
| Octal | 8 | 0–7 | Unix file permissions |
| Decimal | 10 | 0–9 | Human everyday use |
| Hexadecimal | 16 | 0–9, A–F | Memory addresses, colours |

:::{tip} The Golden Rule
Every number system follows the **same algorithm** — only the base changes.
Once you understand one conversion, you understand them all.
:::

---

## 1.2 · Binary → Decimal

To convert **binary to decimal**, multiply each bit by its positional power of 2 and sum:

$$
1011_2 = 1 \times 2^3 + 0 \times 2^2 + 1 \times 2^1 + 1 \times 2^0
= 8 + 0 + 2 + 1 = 11_{10}
$$

### Live Code — Binary to Decimal

```{code-cell} python3
def binary_to_decimal(binary_str: str) -> int:
    """Convert a binary string (e.g. '1011') to a decimal integer."""
    binary_str = binary_str.strip().lstrip('0b').lstrip('0B')
    result = 0
    for i, bit in enumerate(reversed(binary_str)):
        if bit not in ('0', '1'):
            raise ValueError(f"Invalid binary digit: '{bit}'")
        result += int(bit) * (2 ** i)
    return result

# --- Try it ---
examples = ['1011', '11111111', '1010', '100000']
for b in examples:
    print(f"  {b:>10} (bin)  →  {binary_to_decimal(b):>5} (dec)  [Python built-in: {int(b, 2)}]")
```

:::{note} Python Built-ins
Python has `int('1011', 2)` for binary→decimal and `bin(11)` for decimal→binary.
The manual function above shows you *how* it works under the hood.
:::

---

## 1.3 · Decimal → Binary

Repeatedly **divide by 2** and collect the remainders bottom-to-top:

$$
11 \div 2 = 5\ R\ \mathbf{1} \quad
5  \div 2 = 2\ R\ \mathbf{1} \quad
2  \div 2 = 1\ R\ \mathbf{0} \quad
1  \div 2 = 0\ R\ \mathbf{1}
\quad \Rightarrow \quad \mathbf{1011}_2
$$

```{code-cell} python3
def decimal_to_binary(n: int) -> str:
    """Convert a non-negative decimal integer to a binary string."""
    if n == 0:
        return '0'
    bits = []
    while n > 0:
        bits.append(str(n % 2))
        n //= 2
    return ''.join(reversed(bits))

# --- Try it ---
examples = [11, 255, 10, 32, 1024]
for d in examples:
    print(f"  {d:>6} (dec)  →  {decimal_to_binary(d):>12} (bin)  [Python: {bin(d)}]")
```

---

## 1.4 · Decimal → Hexadecimal

Hex uses base 16. Digits above 9 are letters: `A=10, B=11, C=12, D=13, E=14, F=15`.

Divide by 16 and collect remainders, mapping values ≥ 10 to letters:

```{code-cell} python3
HEX_DIGITS = '0123456789ABCDEF'

def decimal_to_hex(n: int) -> str:
    """Convert a non-negative decimal integer to a hexadecimal string."""
    if n == 0:
        return '0'
    digits = []
    while n > 0:
        digits.append(HEX_DIGITS[n % 16])
        n //= 16
    return ''.join(reversed(digits))

# --- Try it ---
examples = [255, 16, 256, 4096, 65535]
for d in examples:
    print(f"  {d:>6} (dec)  →  {decimal_to_hex(d):>6} (hex)  [Python: {hex(d)}]")
```

---

## 1.5 · Hexadecimal → Binary

The neat trick: each hex digit maps to exactly **4 binary bits** (a nibble):

| Hex | Binary | | Hex | Binary |
|---|---|---|---|---|
| 0 | 0000 | | 8 | 1000 |
| 1 | 0001 | | 9 | 1001 |
| 2 | 0010 | | A | 1010 |
| 3 | 0011 | | B | 1011 |
| 4 | 0100 | | C | 1100 |
| 5 | 0101 | | D | 1101 |
| 6 | 0110 | | E | 1110 |
| 7 | 0111 | | F | 1111 |

```{code-cell} python3
def hex_to_binary(hex_str: str) -> str:
    """Convert a hexadecimal string to a binary string (groups of 4 bits)."""
    hex_str = hex_str.strip().lstrip('0x').lstrip('0X').upper()
    mapping = {h: format(i, '04b') for i, h in enumerate('0123456789ABCDEF')}
    try:
        binary = ' '.join(mapping[ch] for ch in hex_str)
    except KeyError as e:
        raise ValueError(f"Invalid hex character: {e}")
    return binary

# --- Try it ---
examples = ['FF', '1A3F', 'DEAD', 'CAFE', 'A0']
for h in examples:
    print(f"  {h:>8} (hex)  →  {hex_to_binary(h)} (bin)")
```

:::{tip} The 4-bit shortcut
When converting `FF` → binary: F=1111, F=1111 → `1111 1111`.
No division needed — just look up each digit individually!
:::

---

## 1.6 · Binary → Hexadecimal

Group binary digits **right to left in sets of 4**, pad with leading zeros if needed, then
look up each group:

```{code-cell} python3
def binary_to_hex(binary_str: str) -> str:
    """Convert a binary string to hexadecimal."""
    binary_str = binary_str.strip().lstrip('0b').lstrip('0B')
    # Pad to multiple of 4
    padding = (4 - len(binary_str) % 4) % 4
    binary_str = '0' * padding + binary_str
    # Split into nibbles and convert
    nibbles = [binary_str[i:i+4] for i in range(0, len(binary_str), 4)]
    hex_digits = [format(int(n, 2), 'X') for n in nibbles]
    return ''.join(hex_digits)

# --- Try it ---
examples = ['11111111', '0001101000111111', '1101111010101101', '1100101011111110']
for b in examples:
    print(f"  {b} (bin)  →  {binary_to_hex(b)} (hex)")
```

---

## 1.7 · 🎛️ Interactive Converter — JupyterLite version

This widget lets you type **any number** and convert it across all bases instantly.
It uses `ipywidgets` and runs fully in the browser with JupyterLite.

```{code-cell} python3
:tags: [interactive]

import ipywidgets as widgets
from IPython.display import display, HTML

# ── Styling helper ──────────────────────────────────────────────
def result_box(label, value, color="#01696f"):
    return f"""
    <div style="background:#f0f8f8;border-left:4px solid {color};
                padding:8px 14px;margin:4px 0;border-radius:4px;font-family:monospace">
        <span style="color:#666;font-size:0.85em">{label}</span><br>
        <strong style="font-size:1.1em;color:{color}">{value}</strong>
    </div>"""

# ── Conversion logic ────────────────────────────────────────────
def do_convert(input_val, from_base):
    try:
        base_map = {"Binary (base 2)": 2, "Decimal (base 10)": 10, "Hexadecimal (base 16)": 16}
        base = base_map[from_base]
        n = int(input_val.strip(), base)
        html = f"""
        <div style="font-family:sans-serif;max-width:420px">
          <h4 style="color:#333;margin-bottom:8px">🔄 Conversion Results</h4>
          {result_box("⬛ Binary (base 2)", bin(n) + f"  =  {bin(n)[2:]}", "#1a5276")}
          {result_box("🔟 Decimal (base 10)", str(n), "#01696f")}
          {result_box("🔶 Hexadecimal (base 16)", hex(n).upper().replace('0X','0x'), "#784212")}
          {result_box("🔢 Octal (base 8)", oct(n), "#4a235a")}
        </div>"""
        output.value = html
    except Exception as e:
        output.value = f'<p style="color:red;font-family:monospace">❌ Error: {e}</p>'

# ── Widgets ─────────────────────────────────────────────────────
style  = {'description_width': '160px'}
layout = widgets.Layout(width='380px')

from_base = widgets.Dropdown(
    options=["Binary (base 2)", "Decimal (base 10)", "Hexadecimal (base 16)"],
    value="Decimal (base 10)",
    description="Input base:",
    style=style, layout=layout
)
input_box = widgets.Text(
    value="255",
    description="Enter number:",
    placeholder="e.g. 255 or 1111 or FF",
    style=style, layout=layout
)
btn    = widgets.Button(description="▶  Convert", button_style="success",
                        layout=widgets.Layout(width='140px', margin='8px 0'))
output = widgets.HTML(value="")

def on_click(_):
    do_convert(input_box.value, from_base.value)

btn.on_click(on_click)
do_convert(input_box.value, from_base.value)  # Show result on load

display(widgets.VBox([from_base, input_box, btn, output]))
```

---

## 1.8 · Summary

:::{admonition} ✅ Key Takeaways
:class: important

1. All number systems are **positional** — only the base differs
2. **Binary ↔ Decimal**: multiply/divide by powers of 2
3. **Hex ↔ Binary**: each hex digit = exactly 4 binary bits (a *nibble*)
4. **Decimal ↔ Hex**: divide by 16, map remainders 10–15 to A–F
5. Python built-ins: `bin()`, `oct()`, `hex()`, `int(x, base)`
:::

---

## 1.9 · MyST Markdown vs. Jupyter Notebook — Which should you use?

:::{list-table} Format Comparison
:header-rows: 1
:widths: 35 30 35

* - Feature
  - MyST Markdown (.md)
  - Jupyter Notebook (.ipynb)
* - File format
  - Plain text — easy to version-control with Git
  - JSON — can create messy Git diffs
* - Writing experience
  - Text editor / VS Code
  - JupyterLab / classic Jupyter
* - Math & admonitions
  - ✅ Native, clean syntax
  - ✅ Supported via MyST extensions
* - Inline outputs (saved)
  - ❌ Re-runs on every build
  - ✅ Can save cell outputs in file
* - Best for
  - Documentation-first content
  - Exploratory, cell-by-cell work
* - Recommended when...
  - You write prose first, add code
  - You experiment interactively first
:::

:::{tip} Our recommendation
For **course textbooks**, MyST Markdown is usually better — clean files, easy Git history,
and it reads like a document. Use notebooks when you want to *prototype* a chapter first,
then consider converting to MyST with `jupytext`.
:::
