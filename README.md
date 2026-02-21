# Swagger to Cloudflare Pages

🌎 Supported Languages: English | [한국어](./docs/README.ko.md)

A GitHub Actions [Composite Action](https://docs.github.com/en/actions/creating-actions/creating-a-composite-action) that converts an OpenAPI/Swagger spec into a Swagger UI static site and deploys it to **Cloudflare Pages** in a single step.

## What it does

1. Reads your OpenAPI/Swagger JSON or YAML file.
2. Generates a Swagger UI static site using [Legion2/swagger-ui-action](https://github.com/Legion2/swagger-ui-action).
3. Deploys the generated files to Cloudflare Pages using [cloudflare/wrangler-action](https://github.com/cloudflare/wrangler-action).

## Prerequisites

- A [Cloudflare Pages](https://pages.cloudflare.com/) project must already be created.
- A Cloudflare API token with **Cloudflare Pages: Edit** permission
- Your Cloudflare Account ID

Store the following values as [GitHub Actions secrets](https://docs.github.com/en/actions/security-guides/encrypted-secrets):

| Secret | Description |
|---|---|
| `CLOUDFLARE_API_TOKEN` | Cloudflare API token |
| `CLOUDFLARE_ACCOUNT_ID` | Cloudflare account ID |

## Inputs

| Input | Required | Default | Description |
|---|---|---|---|
| `spec-file-path` | ✅ | — | Path to the OpenAPI/Swagger spec file (JSON or YAML) |
| `cloudflare-account-id` | ✅ | — | Cloudflare account ID |
| `cloudflare-api-token` | ✅ | — | Cloudflare API token |
| `project-name` | ✅ | — | Cloudflare Pages project name |
| `github-token` | ✅ | — | GitHub token (`secrets.GITHUB_TOKEN`) |
| `output-dir` | ❌ | `swagger-ui` | Directory where static files are generated |

## Usage

```yaml
jobs:
  deploy-api-docs:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Deploy Swagger UI to Cloudflare Pages
        uses: DongminL/swagger-to-cloudflare-pages@v1
        with:
          spec-file-path: build/api-spec/openapi3.yaml
          cloudflare-account-id: ${{ secrets.CLOUDFLARE_ACCOUNT_ID }}
          cloudflare-api-token: ${{ secrets.CLOUDFLARE_API_TOKEN }}
          project-name: my-api-docs
          github-token: ${{ secrets.GITHUB_TOKEN }}
```

### Custom output directory

```yaml
      - name: Deploy Swagger UI to Cloudflare Pages
        uses: DongminL/swagger-to-cloudflare-pages@v1
        with:
          spec-file-path: docs/openapi.json
          cloudflare-account-id: ${{ secrets.CLOUDFLARE_ACCOUNT_ID }}
          cloudflare-api-token: ${{ secrets.CLOUDFLARE_API_TOKEN }}
          project-name: my-api-docs
          github-token: ${{ secrets.GITHUB_TOKEN }}
          output-dir: dist
```

## Notes

- The `github-token` is used by both steps: the Swagger UI action (to access the repository) and the Wrangler action (to post the deployment URL to the Actions summary).
