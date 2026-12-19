# PyTorch Learning

My hands-on notes and exercises while learning the fundamentals of PyTorch.

## What's included

- `tensors.ipynb` — an introductory notebook covering:
  - creating tensors and setting random seeds
  - tensor shapes and data types
  - arithmetic, element-wise, reduction, and matrix operations
  - special and in-place operations
  - copying tensors, reshaping, and moving tensors to a GPU
  - converting between NumPy arrays and PyTorch tensors

## Getting started

1. Clone this repository and enter the project folder.
2. Create and activate a virtual environment (recommended):

   ```bash
   python -m venv .venv
   # Windows PowerShell
   .venv\Scripts\Activate.ps1
   ```

3. Install the dependencies:

   ```bash
   pip install -r requirements.txt
   ```

4. Start Jupyter and open the notebook:

   ```bash
   jupyter notebook tensors.ipynb
   ```

## GPU note

The notebook includes examples that use CUDA when a compatible GPU is available. The default `torch` install may be CPU-only depending on your system. For a CUDA-specific installation, follow the selector on the [official PyTorch installation page](https://pytorch.org/get-started/locally/).

## Requirements

- Python 3.10 or newer
- PyTorch
- NumPy
- Jupyter Notebook

## License

This project is for learning and personal practice.
