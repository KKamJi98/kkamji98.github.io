---
title: Theme overrides registry
updated: 2026-12-11
type: architecture
status: current
---

# Theme Overrides (Gem Customizations)

이 블로그는 `jekyll-theme-chirpy`를 **gem**으로 사용합니다 (`Gemfile`: `~> 7.3`, 이 작업에서 검증한 설치 `7.6.0`).
gem 테마 파일을 직접 수정할 수 없으므로, **같은 경로에 파일을 두어 덮어쓰는(override)** 방식으로 커스텀합니다.
이 문서는 gem 기본 동작 위에 수동으로 얹은 변경을 추적하는 **레지스트리**입니다. 새 커스텀을 추가하면 여기에도 항목을 남깁니다.

## Override 메커니즘 (중요)

| 대상 | override 방법 | 동작 여부 |
| :--- | :--- | :--- |
| `_includes/*.html`, `_layouts/*.html` | repo 같은 경로에 파일을 두면 gem 파일을 **완전 대체** | 정상 동작 |
| `_data/*.yml` | 같은 경로 파일이 우선 | 정상 동작 |
| `_sass/pages/_*.scss` 등 **partial 파일 단위** | gem이 Dart Sass 모듈(`@use`/`@forward`)을 써서 `@forward 'search'`가 **gem 내부 파일을 상대경로로 먼저** 잡음 | **동작 안 함** |
| CSS 규칙 추가/수정 | 진입점 `assets/css/jekyll-theme-chirpy.scss`의 `/* append your custom style below */` 영역에 작성 | 정상 동작 |

> SCSS는 partial 파일을 통째로 override해도 production/dev 모두 반영되지 않는다. 반드시 `assets/css/jekyll-theme-chirpy.scss` 진입점에 규칙을 추가할 것.
{: .prompt-warning}

override는 파일을 **병합이 아니라 통째로 대체**한다. include/layout을 override할 때는 gem 원본 전체 + 변경분을 담은 완성본을 넣어야 한다.

## 검증

```bash
bash tools/test.sh   # production 빌드 + html-proofer (회귀 검증)
bash tools/run.sh    # 로컬 미리보기
```

빌드 후 `_site` 산출물에서 커스텀이 실제 반영됐는지 grep으로 확인한다 (빌드 성공 != override 반영).

---

## Presentation watch page

- `posts/aws-seminar/` presents the existing seminar recording before the retained first-person retrospective. Its canonical URL, publication date, author, source video ID, cover asset and immutable footer remain unchanged.
- `.watch-video` provides a responsive 16:9 player. Only an article containing that player hides its decorative header cover with `article:has(.watch-video) > header .post-meta > .mt-3.mb-3`; cards, social previews and ordinary article covers keep their existing behavior.
- The player loads eagerly without autoplay. Frontmatter `video` is the single source for its embed URL, title and `VideoObject` JSON-LD. The verified YouTube upload time, duration and available thumbnail are not inferred from the blog publication date. `embedUrl` points to the player; a watch-page URL is not a video-file `contentUrl`.
- Run `bundle exec ruby tools/test_video_watch_page.rb` for source and negative controls, `--staged` for indexed inputs, and `--site <production-site>` for the generated page and compiled stylesheet. Pre-commit and Pages CI run the corresponding checks. Confirm actual player prominence, header-cover behavior and overflow in Aside at mobile and desktop widths.
- This makes the page eligible for Google's watch-page assessment; schema alone does not establish the page's main purpose or guarantee video indexing. Search Console validation remains a separate Google-operated outcome after recrawling.
- Official criteria: [Video SEO best practices](https://developers.google.com/search/docs/appearance/video), [Video structured data](https://developers.google.com/search/docs/appearance/structured-data/video).

## Static diagram download helper

- `_includes/diagrams/download.html` is an additive helper, not a gem override.
- Invoke only outside `figure.sd`. The legacy `png=` input may retain a same-origin native PNG provenance path; the helper derives the public `.webp` delivery URL. Inline, download and the scriptless full-size viewer use the same native 1920 x 1080 WebP. Only the article image scales proportionally to article width; it has empty `alt` because the canonical figure stays in the accessibility tree. Full-size display and 100%, 125% and 150% zoom belong to the explicitly user-selected viewer. No JavaScript, alternate drawing, viewport-specific image variant, or forced inline image scrolling.
- The ARC Overview post does not activate `arc_diagram_fixed_fhd`. Its inline image follows the existing article-width proportional rule while preserving the original 1920 x 1080 raster and explicit full-size/zoom link. The legacy opt-in helper/CSS is retained without changing other posts, source/export fixtures or viewers. Compare the full article flow with existing posts at mobile and desktop widths; do not mistake fixed-size source/export success for an acceptable inline reading experience.
- CSS clips mapped semantic figures visually without `display:none` or `aria-hidden`, and fixes the source/export palette to white with dark text in all site modes. The fixed-coordinate SVG is rendered through the approved Aside path; the semantic source and the same SVG are verified together. Source/export input changes require fresh render evidence; inline-only display changes must preserve source/export geometry and require a fresh delivery build/check. Older dark or resized PNGs are not a verified native light release.
- Covers are separate assets, not body diagrams selected by extension or FHD dimensions. `refactor-content.html` tags only explicit home/post preview covers in the verified `/assets/img/diagrams/*.webp` namespace or the exact selected `/assets/img/ai/jev/jev-system-one-banner-neon-fhd.webp`, `/assets/img/ai/lora/lora-overview-cover.webp`, `/assets/img/ai/vllm/vllm-overview-cover.webp`, `/assets/img/linux/linux-tcp-cve-2026-99634-99676-cover.webp`, `/assets/img/ai/formal-verification/riemann-lean-verification-cover.webp` and `/assets/img/system/redis/redis-request-path-cover.webp` paths with `diagram-cover`, supplies native 1920 x 1080 HTML dimensions, and uses a separate 16:9 cover rule. The neon cover is independent of the white explanatory diagram; preserve the original 1600 x 900 neon SVG/WebP as rollback inputs and render the vector source to native FHD without resampling its old raster. This avoids the gem's 1200 x 630 preview fallback without changing ordinary covers or opt-in body diagrams.
- Reviewed BODY native updates retain `old_png` as original occurrence provenance and render their exact declared `new_png`/WebP in the article and viewer. The viewer generator accepts the date-scoped update namespace only when the declared include, old hashed path and new path match the mapped occurrence; do not widen its URL regex to arbitrary PNG files. The same native-update evidence is authenticated by the release gate before publication.
- The Jev decision pipeline (`20261018` native update) keeps State, Jev and Policy on one axis with Shadow/Escalate in the right column, and adds the post's request fields, the three parallel Jev answers, the five example policy conditions and the three measured outcomes. Jev cards use the cover gradient (`#6e77ff` to `#2ed6b8`); connectors stay grey. The paint comes from optional `svg_document` overrides, so other sources keep their bytes. The `20261014` output remains as history.
- Every referencing body-diagram occurrence is mapped by `docs/diagram-downloads.json`. Covers are separate assets, not body diagrams selected by extension or FHD dimensions. The helper follows its canonical include as a sibling; a Jekyll-generated `assets/data/diagram-posts.json` sidecar binds source posts to actual rendered URLs. Source/build assets, native PNG evidence and exact WebP delivery bytes must pass the export/check adapter before publication. Lossless WebP must decode to the same full RGBA pixels as the preserved native PNG.
- Connector acceptance now uses transformed paint and explicit cross-container roles; see [Connector acceptance and recurrence gates](static-diagrams.md#connector-acceptance-and-recurrence-gates). The original role and endpoint contracts are preserved while SVG rectangles, routes, arrowheads, labels and images receive matching geometry and content checks.
- Export and font policy: [Static diagrams](static-diagrams.md#same-source-png-export).
- SAP-C02의 `scp-iam-effective-permissions`, `datasync-agent-requirement`, `transfer-family-endpoint-types`, `control-tower-landing-zone` include는 각각 identity-based 권한 경로의 적용 범위, AWS 스토리지 서비스 간 agent 조건, Internal private IP와 Internet Facing EIP 및 AS2 지원, Landing Zone 4.0의 선택적 구성을 구분한다. 의미 검토는 source, native PNG와 게시용 WebP를 대응하며 이들 include의 개별 의미 수정은 공통 테마 CSS를 변경하지 않는다.

## Overrides 목록

### Code syntax highlighting

- `_plugins/code-highlighting.rb`는 Rouge HCL의 정상 escape, 함수 구두점과 중첩 구분자 처리, Markdown hard line break를 보정하고 Solidity lexer를 등록한다. gem 파일과 `.err` CSS는 변경하지 않는다.
- 언어 지정과 원문 보존 기준, 전체 index 및 production HTML 검사, 업데이트와 rollback은 [Code block rendering](code-block-rendering.md)을 따른다. `tools/test_code_highlighting.rb`와 `kkamji_scripts/blog/check_code_blocks.rb`가 로컬 hook, pre-publish와 Pages build에 연결된다.

### 1. Sidebar quote spacing

- **적용일**: 2026-07-18
- **목적**: 사이트 tagline과 sidebar quote 사이의 공백을 full line break 대신 반 줄 수준으로 축소.
- **파일**:
  - `_includes/sidebar.html`: quote에 `profile-quote` class를 부여하고 별도 `<br>` 제거.
  - `assets/css/jekyll-theme-chirpy.scss`: `#sidebar .profile-quote { margin-top: 0.5rem; }` 추가.
- **검증**: production build 후 생성 CSS와 sidebar markup에서 class 및 margin rule을 확인.

### 2. 검색 결과 페이지네이션

- **적용일**: 2026-06-09
- **gem 버전 기준**: `jekyll-theme-chirpy 7.4.1`
- **출처**: 본인 PR [cotes2020/jekyll-theme-chirpy#2584](https://github.com/cotes2020/jekyll-theme-chirpy/pull/2584) (이슈 #2583). upstream 미머지 상태라 수동 이식.
- **목적**: 기본 검색은 최대 10건만 노출. 변경 후 매칭되는 모든 글을 페이지당 N개로 페이지네이션.
- **성능 재작성(2026-06-09)**: 초기 구현은 PR #2584를 그대로 이식해 `SimpleJekyllSearch`가 매칭 전체를 hidden cache DOM에 렌더하고 `MutationObserver`로 페이지를 잘랐다. `search.json`의 `content`가 `full_text=true`(전체 본문, 약 1.6MB/144건)인데 `limit`을 전체로 올린 탓에, 한 글자 입력마다 수백 개 전체-본문 노드를 동기 렌더해 타이핑이 버벅였다. 이를 데이터 기반(메모리 배열 + debounce + 스니펫 + 현재 페이지만 렌더)으로 재작성해 해소. 이 시점부터 로컬 구현은 PR #2584와 다르다(`SimpleJekyllSearch` 결과 렌더링 미사용). 단, 라이브러리는 테마 `js-selector`가 CDN에서 계속 로드한다(미사용).

| 파일 | 변경 내용 |
| :--- | :--- |
| `_config.yml` | `search.limit`(빈값=전체), `search.per_page: 10` 키 추가 |
| `_includes/search-results.html` | 신규 override. 페이지네이션 `nav` 마크업 추가 |
| `_includes/search-loader.html` | 신규 override. 데이터 기반 페이지네이션 + 관련도 랭킹. `search.json`을 1회 fetch해 메모리 배열로 보관하고, 입력은 debounce(250ms), 현재 페이지만 DOM 렌더(스니펫 ~150자). `SimpleJekyllSearch` 결과 렌더링은 미사용 |
| `assets/css/jekyll-theme-chirpy.scss` | `#search-pagination` 스타일 추가 (원래 PR은 `_sass/pages/_search.scss`였으나 위 메커니즘 이유로 진입점으로 이동) |

- **설정**: `_config.yml`의 `search.per_page`(페이지당 개수), `search.limit`(전체 fetch 상한, 빈값=전체 글).
- **인라인 스크립트 제약**: production은 `compress_html`로 페이지를 한 줄로 접기 때문에 이 loader 안에서는 `//` 주석을 쓸 수 없다(뒤 코드가 전부 주석에 먹혀 `SyntaxError`). 블록 주석만 사용하고, 빌드 후 `python3 kkamji_scripts/blog/check_inline_scripts.py <site>`로 검증한다.
- **rollback 조건**: PR #2584가 upstream에 머지되고 gem을 해당 버전 이상으로 올리더라도, 아래 3의 랭킹/점프 개선은 upstream에 없으므로 되돌리면 검색 품질이 함께 후퇴한다. 롤백은 페이지네이션 기본 동작 한정으로 판단하고, 3의 변경은 별도로 유지 여부를 결정한다. gem 버전 bump 시 include 2개가 gem 신규 변경을 못 받으므로 재검토 필요.

### 3. 검색 관련도 랭킹과 페이지 점프

- **적용일**: 2026-08-15
- **gem 버전 기준**: `jekyll-theme-chirpy 7.4.1`
- **문제 1 (관련도)**: 매칭이 질의 문자열 전체에 대한 substring 검사(`_haystack.includes(query)`)라 `kubernetes helm`처럼 두 단어를 치면 본문에 그 순서로 붙어 있는 글만 걸려 사실상 0건이었다. 점수 개념이 없어 정렬도 최신순 고정이라, 제목이 일치하는 글이 본문에 한 번 스친 최신 글보다 아래로 밀렸다.
- **문제 2 (페이지네이션)**: 테마의 `.pagination` 규칙(`_sass/pages/_home.scss`)이 `#post-list` 밖 top-level 셀렉터라 검색 결과에도 적용되는데, 992px 미만에서 첫/마지막을 제외한 모든 `.page-item`을 숨긴다. 그래서 좁은 화면에서는 화살표만 남았다. 데스크톱에서도 표시 윈도우가 현재±1이고 `...`가 `disabled`라 중간 페이지로 한 번에 갈 수 없었다.

| 파일 | 변경 내용 |
| :--- | :--- |
| `_includes/search-loader.html` | 질의를 공백으로 토큰화해 **모든 토큰이 포함된 글만** 통과(AND). 필드 가중치로 점수 계산(제목 10, 카테고리/태그 4, 본문 1 x 최대 3회) + 제목 구절 일치 15, 본문 구절 일치 5. 점수 내림차순 정렬(동점은 stable sort로 최신순 유지). 스니펫을 첫 매칭 위치 기준으로 잘라 표시. 페이지 윈도우 ±2, `...` 클릭 시 건너뛴 구간 중앙으로 점프, 처음/끝 버튼 추가. 숫자를 항상 노출하므로 모바일 전용 `n / m` 인덱스는 제거 |
| `assets/css/jekyll-theme-chirpy.scss` | `#search-pagination` 안에서 테마의 숨김 규칙을 무효화해 좁은 화면에서도 숫자 노출. `flex-wrap`, `row-gap`, 992px 미만 `column-gap` 추가 |

- **검증(2026-08-15, production build + Playwright)**: `check_inline_scripts.py`로 915 페이지 2,228개 인라인 스크립트 파싱 통과. `kubernetes helm` 41건 이상(기존 0건), `terraform import` 1위가 동명 포스트, 존재하지 않는 토큰을 섞으면 0건(AND 동작 확인). 1400px/500px 양쪽에서 숫자 노출 확인(500px에서 9개 항목 모두 visible, 가로 overflow 없음), 1페이지에서 `...` 한 번으로 중간 페이지 이동 확인.

### 4. 검색 동의어와 코드블록 제외 인덱스

- **적용일**: 2026-08-15
- **gem 버전 기준**: `jekyll-theme-chirpy 7.4.1`

**한/영 교차 검색**: 태그 639개 중 한글이 든 것은 2개뿐이라 글마다 표기를 추가하는 방식은 201개 글을 모두 손봐야 하고 신규 글마다 반복된다. 대신 질의 시점에 확장한다.

| 파일 | 변경 내용 |
| :--- | :--- |
| `_data/search_synonyms.yml` | 신규. 동의어 그룹 목록(`[kubernetes, k8s, 쿠버네티스, 쿠버]` 형태) 60여 개 |
| `_includes/search-loader.html` | `site.data.search_synonyms`를 jsonify로 주입해 `term -> 그룹` Map을 만들고, 각 질의 토큰을 그룹으로 확장. 필드 판정은 그룹 내 아무 표기나 걸리면 성립하고 본문 점수는 표기별 최고값을 쓴다. 스니펫은 확장된 표기 전체를 대상으로 첫 매칭 위치를 찾는다 |

- 그룹에 넣을 영어 표기는 **substring으로 흔한 단어에 숨지 않는 것만** 고른다. `log`(blog), `auth`(author), `cert`(certain)는 의도적으로 제외했다. 파일 상단 주석에 이 규칙을 적어두었다.
- 질의 문자열 그대로가 제목에 있으면 붙는 구절 보너스는 확장 대상이 아니다. 그래서 `k8s`와 `kubernetes`는 결과 집합이 같고 상위 순서만 다르다(질의 철자와 정확히 일치하는 제목이 우선).

**인덱스 크기**: 테마 인덱스는 렌더된 본문 전체를 담아 코드블록(이 블로그 마크다운의 47%)까지 들어갔다. 크기 문제이자 YAML 키/로그 출력이 매칭되는 정밀도 문제였다.

| 파일 | 변경 내용 |
| :--- | :--- |
| `assets/js/data/search.json` | 신규 override. `post.content`를 `<pre`로 split해 `</pre>` 뒤만 이어붙여 코드블록을 제거한 뒤 gem과 동일한 `markdownify | strip_html | ...` 파이프라인 적용. 인라인 `<code>`는 유지하므로 문장 속 명령어/플래그는 그대로 검색된다 |

- **효과(실측)**: raw 2,493,928 B -> **878,420 B**, gzip 731,250 B -> **263,344 B** (64% 감소). 본문 길이 중앙값 6,179자 -> 1,749자.
- **트레이드오프**: 코드블록에만 등장하는 문자열은 더 이상 검색되지 않는다. 확인된 예로 `apiversion`, `imagepullpolicy`는 0건이 된다. 반면 산문에서도 언급되는 `kubectl` 같은 용어는 그대로 걸린다.
- **검증(2026-08-15, production build + Playwright)**: `쿠버네티스`가 `kubernetes`와 동일한 결과 집합(상위 2건 동일), `모니터링`/`인증서`/`관측`이 영문 전용 글에 도달, `테라폼 배포`처럼 한글 다중 토큰도 동작. 인라인 스크립트 2,228개 파싱 통과, `bash tools/test.sh`(빌드 + html-proofer, 915 파일) 통과.
- **후속 판단 기준**: Pagefind 같은 청크 인덱스 전환은 gzip 인덱스가 1MB를 넘어설 때 재검토한다. 현재 263KB에서는 CI에 Node 인덱싱 스텝을 추가할 이득이 없다. Pagefind로 가더라도 한/영 매핑은 사전이 필요하므로 `search_synonyms.yml`은 그대로 쓴다.

### 5. SAP 인증 지도

- **적용일**: 2026-09-07
- **파일**: `_includes/diagrams/aws-certification-map.html`, `_posts/2026/09/2026-08-22-aws-sap-c02-overview.md`, `assets/img/sap-c02/certification-badges/`
- **구조**: Professional, Associate, Foundational의 큰 계층 제목과 별도 Specialty/Business 영역을 사용한다. 공식 배지 13개, 자격증 이름, 시험 코드를 정적으로 모두 표시한다. SAP만 핵심 강조를 적용한다.
- **원본**: AWS 공식 배지의 URL과 원본/표시용 asset 해시는 `certification-badges/sources.json`에 기록한다. 배경/여백 정리와 WebP 압축을 적용한 표시용 자산을 사용한다.
- **표시 정책**: 공통 `.sd` 스타일로 큰 라벨과 고정 FHD 좌표를 적용한다. 화면 크기에 따른 재배치를 금지한다. 선택 버튼, script, 애니메이션은 없다. 이미지에는 `data-static-diagram="true"`를 붙인다.
- **rollback**: include를 이전 WebP 참조로 되돌린다. 원본 spec/Draw.io/WebP는 유지한다.

### 6. Packer Golden AMI 정적 다이어그램

- **적용일**: 2026-09-07
- **파일**: `_includes/diagrams/packer-golden-image.html`, `_posts/2026/01/2026-01-08-packer.md`, `assets/img/packer/diagram/`
- **구조**: 이미지 빌드와 이미지 사용을 분리한다. HCL, 임시 EC2 내부의 Provisioner, Golden AMI, 새 EC2 사이의 관계만 남긴다. 패키지 스택의 반복과 장문 설명을 줄였다.
- **표시 정책**: 공통 `.sd` 스타일을 사용하며 재생 UI, script, 타이머, 이벤트 리스너가 없다. HashiCorp/AWS Labs 아이콘의 commit URL과 SHA256은 `diagram/sources.json`에 기록한다.
- **의미**: `amazon-ebs`의 AMI 생성과 임시 리소스 정리 뒤 선택적 Post-processor가 수행되도록 본문 순서도 맞췄다. 새 서비스 인스턴스 배포는 Packer 바깥 단계로 구분한다.
- **rollback**: include를 `/assets/img/iac/packer-golden-image-flow.webp` 참조로 되돌린다.

### 7. 정적 다이어그램 공통 렌더링

- **적용일**: 2026-09-07
- **파일**: `assets/css/jekyll-theme-chirpy.scss`, `_includes/refactor-content.html`, `_includes/diagrams/static/`, `kkamji_scripts/blog/validate_static_diagrams.py`
- **스타일**: `.sd`로 범위를 제한한 정적 flow, branch, comparison, layer, table 컴포넌트다. 텍스트와 요소의 FHD 좌표 및 native SVG/PNG/WebP의 1920 x 1080 치수를 유지한다. 본문의 opt-in inline 이미지만 글 폭에 맞춰 비례 축소하며 grid를 재배치하지 않는다. 제작 기준과 source catalog는 [Static diagrams](static-diagrams.md)에 있다.
- **테마 override**: Chirpy 7.4.1의 `refactor-content.html` 전체를 기반으로, `data-static-diagram` 이미지에 한해 확대 anchor와 shimmer wrapper 생성 전에 원래 img를 그대로 통과시킨다. 일반 본문 이미지 처리는 gem과 동일하다.
- **검증**: static validator, production build, built HTML의 `.sd` 내부 interactive 요소 0, native 이미지 치수와 전체 decoded 픽셀 동일성을 검사한다. 데스크톱과 360px/390px의 실제 article에서 비례 표시, image/article/document의 가로 overflow 부재, 가독성과 clipping을 확인한다. source/export fixture와 full-size viewer는 별도 검사한다. 정적 CSS 테스트는 브라우저 및 실제 시각 검토를 대신하지 않는다.
- **테마 업그레이드**: refactor-content gem 원본의 변경을 비교해 static marker 예외를 유지한다. 이 override는 전체 파일 대체이므로 gem 변경이 자동 병합되지 않는다.
- **2026-10-20 추가 source**: `ci-cd/arc-runner-slots.html`, `ci-cd/arc-rust-gate-stages.html`, `registry/zot-mirror-path.html`, `registry/zot-digest-trust.html`, `data/databricks/databricks-query-path.html`, `data/databricks/databricks-grant-binding.html`. 새 `.sd` 컴포넌트나 테마 override는 없다. 기존 클래스(`sd-lane`, `sd-node`, `sd-arrow`, `sd-note`)만 쓰고 좌표는 `fhd_svg.py`의 `AUTHORED_LAYOUTS`에 직접 적는다.
- **2026-10-21 추가 source**: `aws/waf-wcu/waf-wcu-billing-tiers.html`, `aws/waf-wcu/waf-wcu-statement-choice.html`, `aws/waf-wcu/waf-wcu-regex-merge.html`, `aws/waf-wcu/waf-wcu-transform-sharing.html`, `aws/waf-wcu/waf-wcu-label-decision.html`, `aws/waf-wcu/waf-wcu-rule-group-capacity.html`. 새 `.sd` 컴포넌트나 테마 override는 없다. 기존 클래스(`sd-flow`, `sd-node`, `sd-arrow`, `sd-lane`, `sd-band`, `sd-table`, `sd-note`)만 쓰고, 좌표는 `fhd_svg.py`의 기본 밀도 프로필이 정한다. `waf-wcu-billing-tiers`와 `waf-wcu-label-decision`은 간선 라벨이 앞 카드 테두리에 붙지 않도록 `FIXED_LAYOUT_PROFILES`에 `edge_widths` 168과 `edge_label_insets` 12만 지정한다. 카탈로그가 바뀌어 2026-10-20 추가 source 7개도 같은 build에서 다시 렌더한다.

## Native FHD artwork, responsive article display and stylesheet cache

- Diagram canvases, canonical SVG, native PNG and published WebP use exactly 1920 x 1080 pixels and SVG viewBox `0 0 1920 1080`. Preserve artwork and authored coordinates, not an oversized article CSS box. Archived SVG/PNG remain evidence; WebP is a lossless derivative with full decoded RGBA equality.
- Canvas pixels and CSS display size are separate. Only `.diagram-download > img.diagram-inline` scales to article width with `width:100%`, `min-width:0`, `max-width:100%`, `height:auto`, `min-height:0`, `max-height:none` and `aspect-ratio:16 / 9`. Remove duplicate fixed-size inline overrides, including the landscape and Jev pilots. Covers and arbitrary `.webp` images are not selected by these rules.
- Container-query reflow and breakpoint-specific artwork variants remain prohibited. The helper does not force horizontal image scrolling. Image, article and document overflow must be checked in a real browser after image loading. The explicit full-size viewer keeps native display and user-selected zoom; source SVG/export fixture CSS and semantic-source clipping stay unchanged.
- Canonical HTML labels, conditions and image provenance remain in the accessibility tree. Direct-coordinate inline SVG is the visual source; every node, label, edge and image must map back to that preserved source.
- Theme 7.6.0 `head.html` and `swconf.js` overrides retain the same `site.time` build timestamp on the theme stylesheet URL. Rebase both full-file overrides when upgrading the gem.
- See [Static diagrams](static-diagrams.md) for exact FHD authoring, Aside-only rendering, native PNG/WebP dimensions and release gates. `test_responsive_display.py` verifies static rule contracts and `responsive-proportional` metadata, not browser overflow, pixel QA or visual approval. Older 625px/DPR 3.072 or responsive-grid evidence does not prove this contract.

### PWA freshness and safe migration

- `assets/js/dist/sw.min.js` and `assets/js/dist/app.min.js` replace the Chirpy 7.6.0 PWA worker and registration client. These are readable Liquid/JavaScript sources at inherited `.min.js` filenames, not generated vendor bundles. Their frontmatter preserves the exact public `/sw.min.js` and `/app.min.js` URLs. No diagram assets, includes, or content-hash build pipeline are involved.
- Eligible same-origin GET requests, including HTML, CSS, JavaScript, search JSON, and images, use network-first with `fetch(..., { cache: 'no-cache' })`. HTTP caches must revalidate rather than serving a fresh `max-age=600` entry without contacting the server. A network failure falls back only to the current owned cache's exact URL. HTTP error responses remain errors, not disguised stale success. Never-visited pages are not guaranteed offline.
- The existing root/tab/stylesheet resource list is warmed on installation, with individual failures tolerated. Successful basic, non-redirected, complete responses are retained for offline use. Range requests, non-GET methods, cross-origin URLs, deny paths, and interceptor URL prefixes bypass worker caching. `no-store` responses remove an older copy instead of leaving it available offline. Third-party fonts/scripts remain browser-managed and are not guaranteed offline.
- Activation deletes only obsolete `chirpy-<digits>` caches, the namespace used by the inherited timestamp-based configuration. It preserves unrelated caches and does not use global `caches.match`. The existing purge switch also deletes only this namespace.
- Each build embeds its timestamp into the imported `swconf.js?v=...` URL in the main worker. This changes the main script bytes and avoids reusing the old HTTP-cached config even for legacy registrations with default `updateViaCache: 'imports'`. The new client registers with `updateViaCache: 'none'`, checks on visible resume/online events, and checks once per minute while visible and online. No cache-busting query is added to the worker registration URL.
- New clients never reload on `controllerchange`. A waiting worker activates automatically only after every open in-scope window acknowledges the no-reload protocol. A nonresponding or legacy page makes that attempt stop after 1.5 seconds; a later visible client check retries. First installation and natural activation do not claim uncontrolled pages.
- **One-time migration limit:** the already-loaded Chirpy client unconditionally reloads on controller changes. Therefore forcing `skipWaiting()` while such a reader remains open would violate the no-surprise-reload requirement, even without `clients.claim()`. The replacement waits for legacy tabs/PWA windows to close, or honors the old toast's explicit Update click. Closing all blog tabs and reopening is the deterministic migration path; clearing all Safari website data is not required. There is deliberately no promise of immediate automatic migration for a legacy tab kept open indefinitely. Once migrated, modern-only tabs activate updates without a toast, reload, or reload loop.
- Revalidate after a theme upgrade: preserve registration URL/baseurl behavior and compare the upstream app, worker, config, and resource list. Do not restore the old app reload handler or broad cache deletion. Removing the overrides is not an immediate browser rollback; deployed registrations still need an update lifecycle.

Verification from the repository root:

```bash
JEKYLL_ENV=production bundle exec jekyll build --destination /tmp/blog-cache-fix/site
python3 tools/test_pwa.py --site /tmp/blog-cache-fix/site
node --check /tmp/blog-cache-fix/site/sw.min.js
node --check /tmp/blog-cache-fix/site/app.min.js
python3 docs/_meta/docs_lint.py --root .
```

The browser test requires Python Playwright plus installed Chromium and the installed Chirpy gem. It serves the production-built worker/client through an HTTP fixture with a ten-minute HTTP cache, reads the actual gem's legacy worker/client, and exercises freshness, offline fallback, owned-cache cleanup, exclusions, safe legacy migration, and automatic modern update discovery. Chromium coverage is not an iPhone Safari test: validate a pre-existing iOS Safari/PWA registration after deployment, including background/resume and closing all legacy windows.
