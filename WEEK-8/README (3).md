# Week 8 – Generative AI Programming Practical

## Implement Scaled Dot-Product Attention and Multi-Head Attention from Scratch Using PyTorch

This practical implements **Scaled Dot-Product Attention** and **Multi-Head Attention** using PyTorch.

## Project Structure

```text
week8/
├── main.py
└── requirements.txt
```

## Requirements

- Python 3
- PyTorch

## Installation

Install the required package using:

```bash
pip install -r requirements.txt
```

## Run the Program

Execute the Python file:

```bash
python main.py
```

## Implementation

### 1. Scaled Dot-Product Attention

The `scaled_dot_product_attention(Q, K, V, causal=False)` function:

1. Calculates the Query-Key dot products.
2. Scales the scores by the square root of the key dimension.
3. Optionally applies a causal mask.
4. Applies softmax to obtain attention weights.
5. Multiplies the attention weights with the Value tensor.
6. Returns the attention output and attention weights.

### 2. Multi-Head Attention

The `MultiHeadAttention` class:

1. Creates linear projections for Query, Key, and Value.
2. Splits the tensors into multiple attention heads.
3. Applies scaled dot-product attention to the heads.
4. Combines the heads.
5. Applies a final linear projection.
6. Returns the output and attention weights.

## Test Configuration

- Embedding dimension: `8`
- Number of attention heads: `2`
- Input tensor shape: `(1, 3, 8)`

The scaled dot-product attention test uses Query, Key, and Value tensors with shape `(1, 3, 4)`.

## Expected Output

The program prints:

- Query, Key, and Value tensor shapes
- Scaled dot-product attention weights and output
- Multi-head attention input shape
- Number of attention heads
- Multi-head attention weights shape and output
- Output tensor shapes

The numerical tensor values may vary between runs because the program uses randomly generated tensors with `torch.randn()`.

## Requirements File

The `requirements.txt` file contains:

```text
torch
```

## Practical Result

Scaled Dot-Product Attention and Multi-Head Attention are implemented and executed using PyTorch. The program displays attention weights, outputs, and tensor shapes for both methods.
