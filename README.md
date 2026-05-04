# Machine Models: From Bits to Bytes

An interactive Jupyter Book 2 course on number systems and digital arithmetic.

## 📖 Read the book
The book can be read at: `https://yourusername.github.io/machine-models-book`

## 🚀 Run interactively

| Option | How |
|---|---|
| **JupyterLite** (browser, instant) | Click the 🚀 icon → JupyterLite |
| **Binder** (cloud) | Click the 🚀 icon → Binder |
| **Local** | See below |

## 💻 Run locally

```bash
pip install -r requirements.txt
jb build .
```

## 📁 Project Structure

```
machine-models-book/
├── myst.yml                              # Book configuration
├── requirements.txt                      # Python dependencies
├── environment.yml                       # Conda environment (for Binder)
└── chapters/
    ├── banner.jpg                        # Landing page image
    ├── landing.md                        # Landing / home page
    ├── intro.md                          # Introduction chapter
    ├── ch01_number_systems_myst.md       # Chapter 1 (MyST Markdown)
    └── ch01_number_systems_notebook.ipynb # Chapter 1 (Jupyter Notebook)
```
