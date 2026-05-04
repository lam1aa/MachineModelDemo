---
title: "Chapter 1: Number Systems"
subtitle: "MyST Markdown Version — Binary, Decimal & Hexadecimal"
numbering:
  heading_2: true
kernelspec:
  name: python3
  display_name: Python 3
---

# Chapter 1: Number Systems
### *(MyST Markdown Version)*

:::{admonition} 📝 About this version
:class: note
This chapter is written as a **MyST Markdown** (`.md`) file.

**To run the code interactively**, click the 🚀 **rocket icon** at the top-right of this page
and choose **JupyterLite** (instant, no login) or **Binder** (full environment).
:::

---

## 1.1 · The Positional Value System

Every number system is **positional** — the value of each digit depends on its *position*.
You already know this from decimal:

$$
\underbrace{3}_{10^2} \underbrace{4}_{10^1} \underbrace{7}_{10^0}
= 3 \times 100 + 4 \times 10 + 7 \times 1 = 347
$$

| System | Base | Digits used | Common use |
|---|---|---|---|
| Binary | 2 | 0, 1 | CPU, memory storage |
| Octal | 8 | 0–7 | Unix file permissions |
| Decimal | 10 | 0–9 | Human everyday use |
| Hexadecimal | 16 | 0–9, A–F | Memory addresses, colours |

:::{tip} The Golden Rule
Every number system follows the **same algorithm** — only the base changes.
:::

---

## 1.2 · Binary → Decimal

$$
1011_2 = 1 \times 2^3 + 0 \times 2^2 + 1 \times 2^1 + 1 \times 2^0 = 11_{10}
$$

```{code-cell} python3
def binary_to_decimal(binary_str):
    binary_str = binary_str.strip().lstrip('0b').lstrip('0B')
    result = 0
    for i, bit in enumerate(reversed(binary_str)):
        result += int(bit) * (2 ** i)
    return result

for b in ['1011', '11111111', '1010', '100000']:
    print(f"  {b:>10} (bin)  →  {binary_to_decimal(b):>5} (dec)")
```

---

## 1.3 · Decimal → Binary

```{code-cell} python3
def decimal_to_binary(n):
    if n == 0: return '0'
    bits = []
    while n > 0:
        bits.append(str(n % 2))
        n //= 2
    return ''.join(reversed(bits))

for d in:[1][2][3]
    print(f"  {d:>6} (dec)  →  {decimal_to_binary(d):>12} (bin)  [Python: {bin(d)}]")
```

---

## 1.4 · Decimal → Hexadecimal

```{code-cell} python3
HEX_DIGITS = '0123456789ABCDEF'

def decimal_to_hex(n):
    if n == 0: return '0'
    digits = []
    while n > 0:
        digits.append(HEX_DIGITS[n % 16])
        n //= 16
    return ''.join(reversed(digits))

for d in:[4]
    print(f"  {d:>6} (dec)  →  {decimal_to_hex(d):>6} (hex)  [Python: {hex(d)}]")
```

---

## 1.5 · Hexadecimal → Binary

```{code-cell} python3
def hex_to_binary(hex_str):
    hex_str = hex_str.strip().lstrip('0x').lstrip('0X').upper()
    mapping = {h: format(i, '04b') for i, h in enumerate('0123456789ABCDEF')}
    return ' '.join(mapping[ch] for ch in hex_str)

for h in ['FF', '1A3F', 'DEAD', 'CAFE', 'A0']:
    print(f"  {h:>8} (hex)  →  {hex_to_binary(h)} (bin)")
```

---

## 1.6 · Binary → Hexadecimal

```{code-cell} python3
def binary_to_hex(binary_str):
    binary_str = binary_str.strip().lstrip('0b').lstrip('0B')
    padding = (4 - len(binary_str) % 4) % 4
    binary_str = '0' * padding + binary_str
    nibbles = [binary_str[i:i+4] for i in range(0, len(binary_str), 4)]
    return ''.join(format(int(n, 2), 'X') for n in nibbles)

for b in ['11111111', '0001101000111111', '1101111010101101']:
    print(f"  {b} (bin)  →  {binary_to_hex(b)} (hex)")
```

---

## 1.7 · 🎛️ Interactive Converter

:::{admonition} ▶ How to run this widget
:class: important
Click the 🚀 **rocket icon** (top-right) → **JupyterLite** (recommended, instant) or **Binder**.
Once the kernel starts, run the cell to see the live input converter.
:::

```{code-cell} python3
import ipywidgets as widgets
from IPython.display import display, HTML

def result_box(label, value, color="#01696f"):
    return f"""<div style="background:#f0f8f8;border-left:4px solid {color};
        padding:8px 14px;margin:4px 0;border-radius:4px;font-family:monospace">
        <span style="color:#555;font-size:0.85em">{label}</span><br>
        <strong style="font-size:1.1em;color:{color}">{value}</strong></div>"""

def do_convert(input_val, from_base):
    try:
        base_map = {"Binary (base 2)": 2, "Decimal (base 10)": 10, "Hexadecimal (base 16)": 16}
        n = int(input_val.strip(), base_map[from_base])
        out.value = f"""<div style="font-family:sans-serif;max-width:440px">
          <h4 style="color:#333">🔄 Results for <code>{input_val}</code></h4>
          {result_box("⬛ Binary",       bin(n)[2:],            "#1a5276")}
          {result_box("🔟 Decimal",      str(n),                "#01696f")}
          {result_box("🔶 Hexadecimal",  hex(n)[2:].upper(),    "#784212")}
          {result_box("🔢 Octal",        oct(n)[2:],            "#4a235a")}</div>"""
    except Exception as e:
        out.value = f'<p style="color:red">❌ Error: {e}</p>'

style  = {'description_width': '160px'}
layout = widgets.Layout(width='400px')
from_base = widgets.Dropdown(
    options=["Binary (base 2)", "Decimal (base 10)", "Hexadecimal (base 16)"],
    value="Decimal (base 10)", description="Input base:", style=style, layout=layout)
input_box = widgets.Text(
    value="255", description="Enter number:",
    placeholder="e.g. 255  |  1011  |  FF", style=style, layout=layout)
btn = widgets.Button(description="▶  Convert", button_style="success",
                     layout=widgets.Layout(width='150px', margin='8px 0'))
out = widgets.HTML(value="")
btn.on_click(lambda _: do_convert(input_box.value, from_base.value))
do_convert(input_box.value, from_base.value)
display(widgets.VBox([from_base, input_box, btn, out]))
```

---

## 1.8 · Step-by-step Division Visualiser

```{code-cell} python3
import ipywidgets as widgets
from IPython.display import display, HTML

def show_steps(n_str, base_str):
    try:
        n, base = int(n_str.strip()), int(base_str)
        original = n
        digits = "0123456789ABCDEF"
        rows = []
        step = 1
        while n > 0:
            q, r = divmod(n, base)
            rows.append(
                f'<tr style="background:{"#eaf4fb" if step%2==0 else "white"}">'
                f'<td style="text-align:center;padding:5px">{step}</td>'
                f'<td style="text-align:center">{n}</td>'
                f'<td style="text-align:center">{q}</td>'
                f'<td style="text-align:center;color:#c0392b;font-weight:bold">{digits[r]}</td></tr>')
            n = q
            step += 1
        label = "binary" if base == 2 else "hex"
        result = bin(original)[2:] if base == 2 else hex(original)[2:].upper()
        out2.value = f"""<div style="font-family:sans-serif;max-width:500px">
          <h4>📋 {original} (decimal) → {label}</h4>
          <table style="border-collapse:collapse;width:100%;border:1px solid #ddd">
            <thead style="background:#2c3e50;color:white">
              <tr><th style="padding:7px">Step</th><th>Number</th>
                  <th>÷{base}</th><th>Remainder</th></tr>
            </thead><tbody>{''.join(rows)}</tbody></table>
          <p style="margin-top:10px">⬆️ Read remainders <strong>bottom to top</strong></p>
          <div style="background:#1a5276;color:white;padding:12px 18px;border-radius:8px;
                      font-family:monospace;font-size:1.2em;letter-spacing:3px">
            {original} = <strong>{result}</strong> ({label})</div></div>"""
    except Exception as e:
        out2.value = f'<p style="color:red">❌ {e}</p>'

inp2 = widgets.Text(value="42", description="Decimal:",
                    style={'description_width':'80px'},
                    layout=widgets.Layout(width='280px'))
base_sel = widgets.ToggleButtons(
    options=[("÷ 2 → Binary", "2"), ("÷ 16 → Hex", "16")],
    value="2", description="Target base:",
    style={'description_width':'90px', 'button_width':'140px'})
btn2 = widgets.Button(description="▶ Show Steps", button_style="info",
                      layout=widgets.Layout(width='150px', margin='8px 0'))
out2 = widgets.HTML(value="")
btn2.on_click(lambda _: show_steps(inp2.value, base_sel.value))
show_steps(inp2.value, base_sel.value)
display(widgets.VBox([inp2, base_sel, btn2, out2]))
```

---

## 1.9 · Summary

:::{admonition} ✅ Key Takeaways
:class: important

1. All number systems are **positional** — only the base differs
2. **Binary ↔ Decimal**: multiply/divide by powers of 2
3. **Hex ↔ Binary**: each hex digit = exactly 4 binary bits (a *nibble*)
4. **Decimal ↔ Hex**: divide by 16, map remainders 10–15 to A–F
5. Python built-ins: `bin()`, `oct()`, `hex()`, `int(x, base)`
:::