# dspy_experiments

This repo uses [`uv`](https://docs.astral.sh/uv/) with a local `.venv`.

## Included

- latest `dspy`
- `jupyterlab`
- `ipykernel`
- starter notebook: `notebooks/dspy_playground.ipynb`

## Environment

Create a `.env` file in the repo root with your OpenAI API key:

```bash
OPENAI_API_KEY=your_key_here
```

Make sure that key is available in the notebook environment before running the example.

## Open the notebook

```bash
uv run jupyter lab
```

Then open `notebooks/dspy_playground.ipynb`.

## Kernel

A Jupyter kernel named `dspy_experiments` is registered for this environment.
