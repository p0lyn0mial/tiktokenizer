![Tiktokenizer](https://user-images.githubusercontent.com/1443449/222597674-287aefdc-f0e1-491b-9bf9-16431b1b8054.svg)

***

# Tiktokenizer

Online playground for `openai/tiktoken`, calculating the correct number of tokens for a given prompt.

Special thanks to [Diagram](https://diagram.com/) for sponsorship and guidance.

https://user-images.githubusercontent.com/1443449/222598119-0a5a536e-6785-44ad-ba28-e26e04f15163.mp4

## Local development

1. `cp .env.example .env`
2. Create a [Hugging Face](https://huggingface.co/) access token with **read** scope and add it to `HF_API_KEY` in `.env`. 
3. Run `yarn install`.
4. Start the dev server with `yarn dev` and visit `http://localhost:3000`.

> Some tokenizers (e.g. Meta Llama 3 or Gemma) are gated repositories on Hugging Face. If your account has not accepted their licenses yet, those downloads will fail. Set `SKIP_MODEL_DOWNLOADS` in `.env` to a comma-separated list of model slugs (matching the entries in `src/models`) to temporarily bypass them, then remove the overrides once you obtain access so their tokenizers are cached locally. Example:
>
> ```bash
> HF_API_KEY="hf_..."
> SKIP_MODEL_DOWNLOADS="meta-llama/Meta-Llama-3-8B,meta-llama/Meta-Llama-3-70B,google/gemma-7b"
> ```
>
> The access token is probably still required because the script downloads every open-source tokenizer that you haven’t opted out of; the skip list only prevents fetches for models you cannot access yet.

## Acknowledgments

- [T3 Stack](https://create.t3.gg/)
- [shadcn/ui](https://github.com/shadcn/ui)
- [openai/tiktoken](https://github.com/openai/tiktoken)
