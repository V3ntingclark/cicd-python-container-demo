# CI/CD Python Container Demo

A small learning project. Every time you push code, GitHub robots check it, build it into a container, and publish it.

## The story (like you're 5)

Imagine you bake a cake (your code).
1. **Lint** = a helper checks your recipe is neat.
2. **Test** = a helper tastes the cake to see if it works.
3. **Secret scan** = a helper makes sure you did not leave your house key in the cake.
4. **Build** = you put the cake in a box (a Docker container).
5. **Publish** = you put the box on a shelf (GitHub Container Registry) so anyone can pick it up.

If any helper says "no", the cake never reaches the shelf.

## Flow

```mermaid
flowchart LR
    A[git push] --> B[Lint + Test]
    A --> C[Secret scan]
    B --> D[Build Docker image]
    C --> D
    D --> E{On main?}
    E -- yes --> F[Publish to ghcr.io]
    E -- no --> G[Build only]
```

## Files

| File | What it does |
|---|---|
| `app/main.py` | The tiny Flask app (`/` and `/health`) |
| `tests/test_main.py` | Tests for the app |
| `Dockerfile` | Recipe for the container box |
| `.github/workflows/ci.yml` | The robot instructions (GitHub Actions) |
| `requirements*.txt` | Python packages needed |

## Run it on your computer

```bash
pip install -r requirements-dev.txt
ruff check .
pytest -q

docker build -t cicd-demo .
docker run -p 8000:8000 cicd-demo
# open http://localhost:8000
```

## Run the published container

```bash
docker run -p 8000:8000 ghcr.io/v3ntingclark/cicd-python-container-demo:latest
```

## Ideas for next steps

- Add a deploy job (cloud VM, Azure Container Apps, or Kubernetes).
- Add Trivy image scanning.
- Add Dependabot for package updates.
