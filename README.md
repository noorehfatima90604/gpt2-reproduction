# Let's reproduce GPT-2 (124M) 

**Author:** noor fatima

Code following Andrej Karpathy's lecture
[Let's reproduce GPT-2 (124M)](https://www.youtube.com/watch?v=l8pRSuU81PU).

- `play.ipynb` — exploring the OpenAI GPT-2 checkpoint (state_dict, wte, wpe, text generation)
- `train_gpt2.py` — GPT-2 written from scratch, loading OpenAI weights, DataLoaderLite,
  cross-entropy loss, weight sharing, initialization, training the 124M model for 50 steps on Tiny Shakespeare

Runs on CPU.

## How to run
    python -m venv venv
    venv\Scripts\activate
    python -m pip install torch --index-url https://download.pytorch.org/whl/cpu
    python -m pip install tiktoken "transformers<5" matplotlib ipykernel
    python train_gpt2.py

