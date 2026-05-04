---
title: Introduction
subtitle: Goals, Objectives, and Roadmap
numbering:
  heading_2: true
---

# Introduction

Welcome to **Machine Models: From Bits to Bytes** — an interactive course on the number systems
that form the foundation of every computing device ever built.

:::{admonition} 🎯 Course Goal
:class: important

By the end of this course, you will be able to **confidently convert numbers between binary,
decimal, and hexadecimal** — and understand *why* computers use each representation.
:::

---

## Why Number Systems Matter

When you type the letter `A` on your keyboard, the computer does not store the letter itself.
It stores the number **65**. In binary, that is `01000001`. In hexadecimal, it is `0x41`.

Every image, every sound, every instruction in every program is ultimately stored as a pattern
of **0s and 1s**. Understanding number systems is the first step to understanding how machines
think.

:::{note} A Quick Reality Check
You already know one number system perfectly: **decimal** (base 10). This course will show you
that binary and hexadecimal follow the exact same logic — just with a different *base*.
Once you see the pattern, conversions become mechanical and fast.
:::

---

## Learning Objectives

After completing this course, you will be able to:

1. **Explain** the positional value system and how it applies to any base
2. **Convert** numbers between binary (base 2), decimal (base 10), and hexadecimal (base 16)
3. **Use Python** to verify and automate conversions
4. **Apply** interactive tools to explore any number you choose
5. **Recognise** common binary and hex patterns used in computing (e.g., `0xFF`, `0b1010`)

:::{admonition} 📋 Prerequisites
:class: tip

- Basic arithmetic (addition, multiplication, division)
- No programming experience required — Python snippets are explained line by line
- Curiosity about how computers work!
:::

---

## Book Outline

### Chapter 1 — Number Systems (MyST Markdown version)

A fully explained, narrative-driven chapter written in **MyST Markdown**. This is the recommended
format for authors who prefer writing documentation-style content with embedded executable cells.

You will learn:
- The positional value system
- Binary to Decimal conversion (step by step)
- Decimal to Binary conversion
- Hexadecimal and its relationship to binary
- Full interactive widgets to try any conversion yourself

### Chapter 2 — Number Systems (Jupyter Notebook version)

The **exact same content** as Chapter 1, but written as a `.ipynb` Jupyter Notebook. This format
is familiar to anyone who has used JupyterLab or classic Jupyter. It is great for exploratory,
cell-by-cell work.

:::{seealso} MyST Markdown vs. Jupyter Notebook — Which should I use?
See the comparison table at the end of Chapter 1 (MyST version) for a full breakdown of when
to choose each format for authoring your own Jupyter Book chapters.
:::

---

## How Chapters are Structured

Each content chapter follows this pattern:

:::{list-table} Chapter Structure
:header-rows: 1
:widths: 20 80

* - Section
  - Purpose
* - 📖 **Concept**
  - Plain-language explanation with diagrams and examples
* - 🧮 **Step-by-step**
  - Manual worked example so you understand the algorithm
* - 💻 **Live Code**
  - Python cell — run it, read it, modify it
* - 🎛️ **Interactive Widget**
  - Input your own number and see the result instantly
* - ✅ **Summary**
  - Key points to remember
:::

---

:::{admonition} 🚀 Ready to start?
:class: tip

Head to **Chapter 1 → Number Systems (MyST)** to begin. Remember: you can run any code cell
by clicking the **▶ Run** button, or launch the full interactive environment using the
🚀 rocket icon at the top of the page.
:::
