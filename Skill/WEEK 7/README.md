# Week 7 - Next Token Probability Analysis

## Objective
To inspect next-token probabilities, logits, and top-k candidates using GPT-2.

## Tools and Technologies
- Python
- PyTorch
- Hugging Face Transformers
- GPT-2 (openai-community/gpt2)

## Implementation
1. Loaded the GPT-2 tokenizer and model.
2. Provided four text prompts.
3. Converted prompts into token IDs.
4. Extracted next-token logits.
5. Applied Softmax to calculate probabilities.
6. Used Top-K to identify the five most probable next tokens.
7. Saved the results into a CSV file.

## Prompts
- The cat is
- Artificial intelligence is
- India is a
- Machine learning helps

## Output
Generated `week7_probability_results.csv` containing:
- Prompt
- Rank
- Candidate Token
- Token ID
- Probability

Total results: 20 candidate predictions.

## Result
Successfully analyzed next-token probabilities using GPT-2 and exported the results to CSV.