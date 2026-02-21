# Swagger to Cloudflare Pages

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
| `openapi_file_path` | ✅ | — | OpenAPI/Swagger 스펙 파일 경로 (JSON 또는 YAML) |
| `cloudflare_account_id` | ✅ | — | Cloudflare 계정 ID |
| `cloudflare_api_token` | ✅ | — | Cloudflare API 토큰 |
| `project_name` | ✅ | — | Cloudflare Pages 프로젝트 이름 |
| `github_token` | ✅ | — | GitHub 토큰 (`secrets.GITHUB_TOKEN`) |
| `output_dir` | ❌ | `swagger-ui` | 정적 파일이 생성될 디렉토리 이름 |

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
          openapi_file_path: build/api-spec/openapi3.yaml
          cloudflare_account_id: ${{ secrets.CLOUDFLARE_ACCOUNT_ID }}
          cloudflare_api_token: ${{ secrets.CLOUDFLARE_API_TOKEN }}
          project_name: my-api-docs
          github_token: ${{ secrets.GITHUB_TOKEN }}
```

### 출력 디렉토리 커스텀

```yaml
      - name: Swagger UI를 Cloudflare Pages에 배포
        uses: DongminL/swagger-to-cloudflare-pages@v1
        with:
          openapi_file_path: docs/openapi.json
          cloudflare_account_id: ${{ secrets.CLOUDFLARE_ACCOUNT_ID }}
          cloudflare_api_token: ${{ secrets.CLOUDFLARE_API_TOKEN }}
          project_name: my-api-docs
          github_token: ${{ secrets.GITHUB_TOKEN }}
          output_dir: dist
```

## 참고 사항

- `github_token`은 두 스텝 모두에서 사용됩니다: Swagger UI Action(저장소 접근)과 Wrangler Action(Actions Summary에 배포 URL 표시).