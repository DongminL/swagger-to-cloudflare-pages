# Swagger to Cloudflare Pages

🌎 지원하는 언어: [English](../README.md) | 한국어

OpenAPI/Swagger 스펙을 Swagger UI 정적 사이트로 변환하고, **Cloudflare Pages**에 단일 스텝으로 배포하는 GitHub Actions [Composite Action](https://docs.github.com/en/actions/creating-actions/creating-a-composite-action)입니다.

## 동작 방식

1. OpenAPI/Swagger JSON 또는 YAML 파일을 읽습니다.
2. [Legion2/swagger-ui-action](https://github.com/Legion2/swagger-ui-action)을 사용해 Swagger UI 정적 사이트를 생성합니다.
3. [cloudflare/wrangler-action](https://github.com/cloudflare/wrangler-action)을 사용해 생성된 파일을 Cloudflare Pages에 배포합니다.

## 사전 준비

- [Cloudflare Pages](https://pages.cloudflare.com/) 프로젝트가 미리 생성되어 있어야 합니다.
- **Cloudflare Pages: Edit** 권한이 부여된 Cloudflare API 토큰
- Cloudflare 계정 ID

아래 값을 [GitHub Actions Secrets](https://docs.github.com/en/actions/security-guides/encrypted-secrets)으로 등록하세요:

| Secret | 설명 |
|---|---|
| `CLOUDFLARE_API_TOKEN` | Cloudflare API 토큰 |
| `CLOUDFLARE_ACCOUNT_ID` | Cloudflare 계정 ID |

## Inputs

| Input | 필수 | 기본값 | 설명 |
|---|---|---|---|
| `spec-file-path` | ✅ | — | OpenAPI/Swagger 스펙 파일 경로 (JSON 또는 YAML) |
| `cloudflare-account-id` | ✅ | — | Cloudflare 계정 ID |
| `cloudflare-api-token` | ✅ | — | Cloudflare API 토큰 |
| `project-name` | ✅ | — | Cloudflare Pages 프로젝트 이름 |
| `github-token` | ✅ | — | GitHub 토큰 (`secrets.GITHUB_TOKEN`) |
| `output-dir` | ❌ | `swagger-ui` | 정적 파일이 생성될 디렉토리 이름 |

## 사용 방법

```yaml
jobs:
  deploy-api-docs:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Swagger UI를 Cloudflare Pages에 배포
        uses: DongminL/swagger-to-cloudflare-pages@v1
        with:
          spec-file-path: build/api-spec/openapi3.yaml
          cloudflare-account-id: ${{ secrets.CLOUDFLARE_ACCOUNT_ID }}
          cloudflare-api-token: ${{ secrets.CLOUDFLARE_API_TOKEN }}
          project-name: my-api-docs
          github-token: ${{ secrets.GITHUB_TOKEN }}
```

### 출력 디렉토리 커스텀

```yaml
      - name: Swagger UI를 Cloudflare Pages에 배포
        uses: DongminL/swagger-to-cloudflare-pages@v1
        with:
          spec-file-path: docs/openapi.json
          cloudflare-account-id: ${{ secrets.CLOUDFLARE_ACCOUNT_ID }}
          cloudflare-api-token: ${{ secrets.CLOUDFLARE_API_TOKEN }}
          project-name: my-api-docs
          github-token: ${{ secrets.GITHUB_TOKEN }}
          output-dir: dist
```

## 참고 사항

- `github-token`은 두 스텝 모두에서 사용됩니다: Swagger UI Action(저장소 접근)과 Wrangler Action(Actions Summary에 배포 URL 표시).