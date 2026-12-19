# SHA-256 from Scratch

This project implements the SHA-256 hashing algorithm in Python using NumPy. The implementation is built step by step in a Jupyter notebook, following the Secure Hash Standard ([FIPS 180-4](https://doi.org/10.6028/NIST.FIPS.180-4)).

The aim of the project is to understand how SHA-256 works internally, from processing the input message to generating the final hash. No hashing libraries are used to implement the algorithm. `hashlib` is only used to test the implementation against the expected results.

## What's in the Notebook

The implementation is split into six problems in `problems.ipynb`. Each problem builds on the previous one.

| Problem | Description |
|---|---|
| 1. Representing SHA-256 data | Covers 32-bit words, byte messages, 512-bit blocks and big-endian integers. |
| 2. Bitwise operations | Implements the SHA-256 functions such as `Ch`, `Maj`, `Sigma0`, `Sigma1`, `sigma0` and `sigma1` using `np.uint32`. |
| 3. Generating the constants | Implements `primes(n)` and generates the 64 round constants from the cube roots of the first 64 prime numbers. |
| 4. Padding and parsing | Implements `block_parse(msg)` to pad messages and split them into 512-bit blocks. |
| 5. The compression function | Implements the message schedule and the 64 rounds of the SHA-256 compression function. |
| 6. Complete SHA-256 | Combines everything into `sha256(msg)` and tests it against Python's `hashlib.sha256`. |

Each function includes a docstring, an explanation in Markdown and tests using `assert` statements.

## Requirements

To run the notebook, you'll need:

- Python 3.10 or newer
- NumPy
- Jupyter Notebook (or VS Code with the Jupyter extension)

`hashlib` is included with Python, so it doesn't need to be installed separately.

## Running the Project

Clone the repository and create a virtual environment:

```bash
git clone https://github.com/tomas-og/computational-theory.git
cd computational-theory
python -m venv .venv
```

Activate the virtual environment:

**Windows (PowerShell)**

```powershell
.venv\Scripts\Activate.ps1
```

**macOS / Linux**

```bash
source .venv/bin/activate
```

Install the required packages:

```bash
pip install numpy jupyter
```

Open the notebook:

```bash
jupyter notebook problems.ipynb
```

Once the notebook is open, select **Kernel > Restart Kernel and Run All** to run the full implementation. The cells should be executed in order, as each problem uses functions defined in the previous sections.

## Testing

The notebook includes tests for the individual functions and the complete SHA-256 implementation.

When a test passes, it prints:

`The code is running:`

If a test fails, an `AssertionError` is raised.

There is also a test based on the one-million-byte example from the standard. This test takes longer to run and may take up to a minute.

## Example

The following example shows the output of hashing the message `abc`:

```python
sha256(b"abc")
```

Output:

```text
ba7816bf8f01cfea414140de5dae2223
b00361a396177a9cb410ff61f20015ad
```

The `sha256` function takes a `bytes` object and returns the hash as a 64-character lowercase hexadecimal string.

To hash a string, it must first be encoded:

```python
sha256("hello".encode("utf-8"))
```
