# A Python Low-Dependency C-Extension Builder

In python projects I often need multiple small C-Extension modules to do the heavy computational lifting. Over the years, I have found that most C-Extension build systems and frameworks become an unnecessary annoyance that must be kept up-to-date when all I really need is a small python module wrapping a few compiled C functions - not much more than a ```Hello, World!``` that can easily be included via ```pip install```.

For these cases, I now use this project instead. It is a lightweight, single-file build system for creating Python C-extensions. It is one file (`builder.py` which can easily just be copied as a file to wherever you want to avoid a ```git clone```) which uses **only the Python Standard Library** (Python 3.13+) and a C compiler to compile the C code, generate wheels, and scaffold new projects, avoiding the hassle of re-writing standard C boilerplate. It acts as both a **PEP 517 Build Backend** (installable via `pip`) and a **Project Generator**.

It is extremely minimal by design, only tested on Linux, and there are no plans to add any features to it, but feel free to hack it however you want. For complicated projects and feature-rich build systems, look elsewhere.

## 🚀 Features

*   **Very few Dependencies:** No external build tools required. Just Python and a C compiler (`cc`, `gcc`, or `clang`).
*   **Project Scaffolding:** Instantly generate a directory structure with placeholder C source, Python wrapper, Type Stubs (`.pyi`), and Configuration.
*   **PEP 517 Compliant:** Works natively with `pip install .`.
*   **Developer Friendly:** Generates `compile_flags.txt` automatically for **LSP/Neovim/VSCode** C-support.

## 📋 Prerequisites

1.  **Python 3.13+**
2.  **C Compiler:** `cc` (by default, ```pyproject.toml``` configurable)

## 🛠️ Usage

### 1. Setup Project Directory
Create a directory specifically for your extension and place `builder.py` inside it (or you could ```git clone``` the whole thing and rename ```mv``` the folder to whatever name you want).

```bash

git clone https://github.com/zigzag-alchemist/Python_Low_Dependency_C_Extension_Builder
mkdir fastmath
cp Python_Low_Dependency_C_Extension_Builder/builder.py fastmath/
cd fastmath
```

### 2. Scaffold Files
Run the init command to generate the boilerplate files.

```bash
python3 builder.py init fastmath
```

### 3. Build Locally (Optional)
Compile the `.so` (Shared Object) file in the current directory for quick testing.

```
python3 builder.py build
```

### 4. Install into an Application
To use your extension in a separate project (the "Consumer"), use `pip` to install it by path.

```bash
# From your Application's directory, assuming a venv in .venv and that the path to fastmath is in the parent directory:
./.venv/bin/pip install ../fastmath
```

---

## 🏎️ Tutorial: Creating the `palindrome` Module

Here is a complete walk-through on how to use this builder to create a C-extension palindrome checker and use it in a separate application.

### Step 1: Scaffold the Project
Create a folder for your library and initialize it.

```bash
git clone https://github.com/zigzag-alchemist/Python_Low_Dependency_C_Extension_Builder
mkdir palindrome
cp Python_Low_Dependency_C_Extension_Builder/builder.py palindrome/
cd palindrome
python3 builder.py init palindrome
```

This generates:
*   `_palindrome.c`: The C source code (Template).
*   `palindrome.py`: The Python wrapper.
*   `_palindrome.pyi`: Type hinting stubs.
*   `pyproject.toml`: Configuration.
*   `compile_flags.txt`: Config for your C-Language Server.

### Step 2: Implement the C Logic
Open **`_palindrome.c`**. Replace the default template content with the following logic.

**Note:** This code uses specific macros (`MODULE_NAME_STR`, `PYINIT_FUNCTION_NAME`) provided by the builder to handle module naming dynamically based on `pyproject.toml`.

```c
static int c_is_palindrome(const char *str, Py_ssize_t len) {
    if (!str || len <= 0) return 1;

    const char *start = str;
    const char *end = str + len - 1;

    while (start < end) {
        if (*start != *end) return 0;
        start++; end--;
    }
    return 1;
}

static PyObject* py_is_palindrome(PyObject* self, PyObject* args) {
    const char* input_str;
    Py_ssize_t size;
    
    if (!PyArg_ParseTuple(args, "s#", &input_str, &size)) {
        return NULL;
    }
    
    if (c_is_palindrome(input_str, size)) {
        Py_RETURN_TRUE;
    }
    Py_RETURN_FALSE;
}

// Add the method, leave the ending sentinel intact.
static PyMethodDef Methods[] = {
    {"check", py_is_palindrome, METH_VARARGS, "Fast palindrome check implementation."},
    {NULL, NULL, 0, NULL} // Sentinel
};
```

### Step 3: Implement the Python Wrapper
Open **`palindrome.py`**. This file presents the C code to the user in a safe, pythonic way.

```python
try:
    # We import the compiled C extension (prefixed with _)
    import _palindrome
except ImportError:
    raise ImportError("C extension '_palindrome' not found. Please run: python3 builder.py build")

def is_palindrome(text: str) -> bool:
    """
    Checks if a string is a palindrome using a fast C extension.
    """
    if not isinstance(text, str):
        raise TypeError(f"Expected str, got {type(text).__name__}")
        
    # Call the C function defined in Methods[] in the C file
    return _palindrome.check(text)

if __name__ == "__main__":
    # Simple test
    words = ["racecar", "hello", "madam", "python"]
    print(f"{'Word':<10} | Is Palindrome?")
    print("-" * 25)
    for w in words:
        print(f"{w:<10} | {is_palindrome(w)}")
```

### Step 4: Define Type Stubs
Open **`_palindrome.pyi`**. This allows IDEs to understand the C extension.

```python
# Interface definition for the C extension, the ellipsis literal indicates a stub placeholder for the function body
def check(text: str) -> bool: ...
```

### Step 5: Build and Run (Development)
Compile the code in-place to verify it works.

```bash
python3 builder.py build
```
*(You should see output indicating `Building: _palindrome.cpython-...so`)*

Run the Python wrapper:

```bash
python3 palindrome.py
```

### Step 6: Use in Another Project (Integration Test)
Now we will simulate a real-world scenario. We will create a separate consumer application (`my_app`) and install our local `palindrome` library into it.

1.  **Leave the library directory**:
    ```bash
    cd ..
    ```

2.  **Create a consumer project**:
    ```bash
    mkdir my_app
    cd my_app
    ```

3.  **Create a Virtual Environment**:
    ```bash
    python3 -m venv .venv
    ```

4.  **Install the Palindrome Library**:
    We tell `pip` to install the package located in the sibling directory. `pip` will read `pyproject.toml`, call `builder.py`, compile the C code, and install the wheel.
    ```bash
    ./.venv/bin/pip install ../palindrome
    ```

5.  **Run a Test Script**:
    Create a file named `app.py`:
    ```python
    import palindrome
    
    print(f"Is 'racecar' a palindrome? {palindrome.is_palindrome('racecar')}")
    print(f"Is 'builder' a palindrome? {palindrome.is_palindrome('builder')}")
    ```
    
    Run it:
    ```bash
    ./.venv/bin/python3 app.py
    ```

**Expected Output:**
```text
Is 'racecar' a palindrome? True
Is 'builder' a palindrome? False
```

---

## ⚙️ Configuration (`pyproject.toml`)

The builder logic is controlled entirely by `pyproject.toml`. You can modify compiler flags, add source files, or change the extension name here.

```toml
[project]
name = "palindrome"
description = "Fast Palindrome Checker" # This becomes the Module Docstring in C
version = "0.1.0"

[tool.builder]
compiler = "cc"
flags = ["-O3", "-shared", "-fPIC", "-Wall"]
sources = ["_palindrome.c"]
extension_name = "_palindrome"      # The import name for the C part
include_files = ["palindrome.py", "_palindrome.pyi"] # Files to bundle in the wheel
```

## 🧠 IDE Support (Neovim/VSCode)

If your editor complains that `'Python.h' file not found` inside your C file:

1.  Running `python3 builder.py init <name>` automatically generates a **`compile_flags.txt`**.
2.  Ensure your C-Language Server (clangd) is active.
3.  Restart your editor. It will read the flags and find the Python headers.
