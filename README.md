# fia-github-action

The GitHub Action that runs the Factory (`fia event handle`) in a tenant's
workflow. It is public so that public repositories can use it; GitHub does not
let them use an action from a private repository.

`action.yml` is a copy of `action.yml` in `agentictrain/factor-ia`. It runs the
public image `docker.io/josemanuelnavarro/factor-ia:qa` (or the `image` input);
it holds no Factory code. Do not edit it here: change it in factor-ia.

```yaml
- uses: agentictrain/fia-github-action@main
  with:
    image: fia-factory:local
```
