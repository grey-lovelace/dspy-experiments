# DsPY Experiments

Dspy playground to try and recreate some workflows I am used to outside of dspy

# How To

There is a devcontainer with all needed dependencies installed already. If not using that, You should have:

- Python (as called out in the `./python_version` file)
- uv
- docker

After those are taken care of simply run:

- `uv sync`
- `docker compose up -d --wait`

and set your new `.venv` as the kernel in `./main.ipynb`