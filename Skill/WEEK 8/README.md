# WEEK 8 – Multi-Head Attention and Causal Masking

## 1. Aim
To implement Scaled Dot-Product Attention and Multi-Head Attention using PyTorch and understand causal masking.

## 2. Technologies Used
- Python
- PyTorch
- NumPy

## 3. Implementation
1. Created Query, Key and Value tensors.
2. Calculated attention scores using matrix multiplication.
3. Scaled scores using the square root of the key dimension.
4. Applied causal masking to prevent access to future tokens.
5. Converted scores into attention weights using Softmax.
6. Implemented Multi-Head Attention using PyTorch.

## 4. Configuration
- Batch Size: 1
- Sequence Length: 3
- Embedding Dimension: 8
- Number of Attention Heads: 2

## 5. Output
- Scaled Dot-Product Attention weights and output.
- Causal attention weights.
- Multi-Head Attention output.
- Attention weights shape: [1, 2, 3, 3]
- Final output shape: [1, 3, 8]

## 6. Result
Successfully implemented and executed Scaled Dot-Product Attention, Multi-Head Attention and causal masking using PyTorch.