---
title: "모노레포 [2] - Turborepo의 빌드 순서와 캐시 재사용"
description: "쇼핑몰만 고쳤을 때는 한 작업이, 공통 버튼을 고쳤을 때는 세 작업이 실행됐습니다. Turborepo의 실행 기록에서 의존 관계와 캐시 키를 따라가며 그 차이를 확인합니다."
date: 2026-12-17 14:10:00 +0900
author: kkamji
categories: [Development, Frontend]
tags: [monorepo, monorepo-series, turborepo, build-cache, ci-cd]
comments: true
published: true
image:
  path: /assets/img/development/monorepo/turborepo-build-cache.webp
  width: 1920
  height: 1080
  alt: 공통 UI 빌드 뒤에 쇼핑몰과 관리자 빌드가 나란히 실행된 시간 기록
---

쇼핑몰에서 Buy를 Order로 바꾸고 빌드했더니 세 작업이 성공했습니다. 관리자 앱은 건드리지 않았는데 왜 관리자 빌드까지 성공했다고 나올까요?

[Turborepo를 적용하기 전의 예제](/posts/monorepo-shared-ui/)에서 공통 버튼을 쓰는 앱은 `shop`과 `admin`입니다. 두 앱과 `ui`에 똑같이 `build`를 요청하고 실행 기록을 열었습니다. 세 작업 중 실제로 `node build.mjs`를 실행한 곳은 `shop`뿐이었습니다. **성공한 작업 수와 명령을 다시 실행한 횟수는 다릅니다.**

---

## 1. 앱 두 개에 공통 작업 하나가 있을 때

`ui`의 빌드 명령은 `button.mjs`를 `dist/button.mjs`로 복사합니다. 패키지의 `exports`는 이 파일을 가리킵니다. 두 앱은 다음과 같은 코드로 HTML을 만듭니다. 관리자 앱의 `label`은 `Save`입니다.

```javascript
import { mkdirSync, writeFileSync } from 'node:fs';
import { button } from '@demo/ui';
const label = 'Buy';
mkdirSync('dist', {recursive: true});
writeFileSync('dist/index.html', `<!doctype html><title>${label}</title>${button(label)}`);
```

처음에는 셸에서 공통 패키지를 먼저 빌드하고 두 앱을 차례로 실행해도 충분합니다. 다만 쇼핑몰과 관리자 앱 사이에는 기다려야 할 이유가 없습니다. 동시에 실행하려면 공통 작업이 성공한 뒤에만 둘을 시작하고, 어느 한쪽이 실패하더라도 그 실패를 CI에 알려야 합니다. 여기에 같은 입력으로 만든 결과를 다시 쓰려면 무엇이 바뀌었는지도 판단해야 합니다.

Turborepo는 각 패키지의 빌드 스크립트를 대신 작성해 주지 않습니다. 이 예제에서 HTML을 쓰는 주체는 여전히 Node.js입니다. 제가 Turborepo에 맡긴 부분은 스크립트의 순서를 정하고 이미 만든 결과를 재사용하는 일입니다.

### 1.1. 패키지 그래프에서 태스크 그래프로

두 앱의 `package.json`에는 모두 다음 선언이 들어 있습니다.

```json
{
  "dependencies": {
    "@demo/ui": "1.0.0"
  },
  "scripts": {
    "build": "node build.mjs"
  }
}
```

누가 어느 패키지를 사용하는지 나타낸 관계가 패키지 그래프입니다. `shop`과 `admin`은 `ui`에 의존하지만 서로에게 의존하지 않습니다. 여기까지는 소스 파일의 맞춤법 검사도 공통 빌드를 기다려야 하는지 알 수 없습니다.

태스크 그래프에서는 패키지와 명령을 조합한 `@demo/shop#build` 같은 작업 하나가 노드입니다. 루트 `turbo.json`에 다음 규칙을 넣었습니다.

```json
{
  "$schema": "https://turbo.build/schema.json",
  "tasks": {
    "build": {
      "dependsOn": ["^build"],
      "outputs": ["dist/**"]
    }
  }
}
```

`^build`는 현재 패키지가 의존하는 패키지의 `build`를 먼저 완료하라는 뜻입니다. 이 규칙을 두 앱에 적용하면 공통 선행 작업은 `@demo/ui#build` 하나입니다. 두 앱이 요청했다고 해서 공통 작업을 두 번 실행하지는 않습니다. 반면 `^` 없이 `build`를 다른 태스크의 선행 작업으로 적으면 같은 패키지의 `build`를 가리킵니다.

`outputs`는 패키지 디렉터리를 기준으로 저장하고 복원할 파일을 정합니다. 로그를 다시 보는 것과 필요한 파일을 돌려받는 것은 다릅니다. **캐시에 로그만 남아 있다면 새 CI 작업 공간에는 앱이 읽어야 할 파일이 없습니다.**

2022년 LINE Engineering의 UVP 글은 당시의 `pipeline` 설정을 보여 줍니다. 저는 설치한 Turborepo 2.11.17에서 위와 같이 `tasks`를 사용했습니다. 예전 설정을 그대로 옮기지 않고 실제로 생성된 실행 요약에서 두 앱의 선행 작업을 확인했습니다.

---

## 2. 같은 명령을 네 번 실행한 결과

[실험 예제와 실행 기록 내려받기](/assets/downloads/button-lab.zip)

WSL의 Linux x86_64에서 Node.js v26.15.0과 npm 11.21.3을 사용했습니다. 압축을 푼 뒤 `lab` 디렉터리에서 다음과 같이 실행할 수 있습니다. 제가 처음 설치할 때는 `npm install`로 잠금 파일을 만들었고, 아래 명령은 그 파일을 사용합니다. Node.js 버전까지 같아야 같은 시간이 나온다는 뜻은 아닙니다.

```bash
cd lab
npm ci --ignore-scripts --no-audit --no-fund
export TURBO_TELEMETRY_DISABLED=1 TURBO_NO_UPDATE_NOTIFIER=1
node_modules/.bin/turbo --version
node_modules/.bin/turbo run build --cache=local:rw --concurrency=2 --summarize
```

로컬 캐시만 읽고 쓰도록 지정하고 동시 실행 상한을 2로 뒀습니다. 별도의 필터 없이 매번 같은 세 작업을 요청했습니다. `.turbo/runs/`에 생성된 JSON의 `execution.endTime`에서 `execution.startTime`을 뺀 값입니다. 패키지 설치와 배포는 포함하지 않았습니다.

| 입력 상태 | 실행한 작업(MISS) | 재사용한 작업(HIT) | 전체 시간 |
| --- | --- | --- | ---: |
| 처음, 빈 캐시 | ui, shop, admin | 없음 | 338 ms |
| 변경 없음 | 없음 | ui, shop, admin | 14 ms |
| shop의 Buy를 Order로 변경 | shop | ui, admin | 183 ms |
| Order를 유지하고 ui에 클래스 추가 | ui, shop, admin | 없음 | 344 ms |

첫 실행에서 측정한 구간을 시작 시각 순으로 정리했습니다. 시각의 기준은 명령 전체의 시작점입니다.

| 태스크 | 시작 | 종료 | 구간 길이 |
| --- | ---: | ---: | ---: |
| `@demo/ui#build` | 12 ms | 173 ms | 161 ms |
| `@demo/shop#build` | 173 ms | 336 ms | 163 ms |
| `@demo/admin#build` | 173 ms | 338 ms | 165 ms |

공통 빌드가 끝난 173 ms에 두 앱의 작업이 모두 시작됐습니다. 336 ms까지는 두 작업의 실행 구간이 겹칩니다. 세 구간의 길이를 더하면 489 ms이지만 실제 경과 시간은 338 ms입니다. 489 ms는 직렬 실행을 따로 측정한 값이 아니므로 두 수의 차이를 성능 개선 폭이라고 부를 수는 없습니다.

### 2.1. 앱을 고친 경우와 공통 함수를 고친 경우

세 번째 실행에서는 `apps/shop/build.mjs`의 `const label = 'Buy';`만 `const label = 'Order';`로 바꿨습니다. 실행 요약의 `tasks[].hash`를 비교하니 쇼핑몰 작업의 키만 달라졌습니다. `admin`의 파일 내용은 물론이고 `ui`의 결과도 그대로였습니다.

네 번째 실행에서는 그 상태에서 `packages/ui/button.mjs`를 한 줄 고쳤습니다.

```javascript
export const button = text => `<button class="primary">${text}</button>`;
```

`admin` 소스는 한 번도 편집하지 않았습니다. 그런데 이번에는 `ui`의 키가 달라지면서 이 작업을 선행 조건으로 삼은 두 앱의 키도 달라졌습니다. 세 빌드가 모두 실행됐고, 관리자 앱의 파일에서도 다음 태그를 확인했습니다.

```html
<button class="primary">Save</button>
```

여기서 캐시가 HTML을 먼저 비교해서 실행 여부를 결정한 것은 아닙니다. 입력과 선행 작업의 해시 등으로 키를 계산한 뒤 해당 키의 결과가 있는지 찾습니다. 빌드 결과가 같아도 키가 달라질 수 있고, 반대로 중요한 입력을 빠뜨리면 키가 같아도 잘못된 결과를 받을 수 있습니다.

---

## 3. 관리자 앱을 고르지 않은 경우

두 파일을 처음 상태로 되돌리고 캐시는 유지한 채 `shop`만 지정했습니다.

```bash
node_modules/.bin/turbo run build --cache=local:rw --concurrency=2 --summarize --filter=@demo/shop
```

결과는 13 ms였습니다. `shop`과 선행 작업인 `ui`는 둘 다 HIT였습니다. `admin`은 MISS도 HIT도 아닙니다. 실행 요약의 태스크 목록에 없었습니다. 반면 앞에서 쇼핑몰 문구만 고쳤을 때는 `admin`이 목록에 있었고 HIT였습니다.

**필터는 요청할 작업의 범위를 바꾸고, 캐시는 그 범위 안에서 실제 명령을 실행할지 결정합니다.** 선택되지 않은 앱의 `dist` 디렉터리에 이전 실행 파일이 남아 있을 수도 있습니다. 파일이 있다는 이유로 이번 빌드가 만든 배포 대상에 포함하면 안 됩니다.

CI에서 변경된 패키지와 그 영향을 받는 패키지를 고를 때는 `--affected`도 사용할 수 있습니다. 이 옵션은 Git 비교 기준이 필요합니다. 비교할 기준 커밋과 대상 커밋이 모두 체크아웃 이력에 있는지 확인하고, 범위가 의심스러우면 `--dry=json`으로 작업 목록부터 확인합니다. 필요한 이력이 부족하면 전체가 대상이 될 수 있습니다. 위의 13 ms는 이름을 직접 지정한 필터의 측정값입니다.

---

## 4. 캐시를 다른 빌드 서버와 공유하기 전에

로컬 캐시가 비어 있는 새 러너는 앞의 14 ms를 그대로 재현할 수 없습니다. 원격 캐시는 다른 머신에서 같은 키로 만든 산출물과 로그를 가져올 수 있게 합니다. 다만 작은 파일을 만드는 이 예제에서는 전송하고 압축을 푸는 비용이 직접 만드는 비용보다 클 수도 있습니다. 원격 캐시와 실제 CI는 이번에 측정하지 않았습니다.

제가 CI에 적용하기 전에 먼저 확인할 것은 캐시 적중률보다 결과의 정확성입니다.

- **입력**: 빌드가 `PUBLIC_API_URL`을 HTML에 기록한다면 해당 태스크의 `env`에 넣어 값이 달라질 때 키도 바뀌게 한다. `passThroughEnv`로 전달만 한 값은 키에 반영되지 않는다.
- **출력**: 새 작업 공간에서 캐시를 복원하고 실제 서비스에 필요한 파일이 있는지 확인한다. `inputs`를 좁힐 때는 기본 파일 집합을 대체한다는 점과 `$TURBO_DEFAULT$`의 필요성을 검토한다.
- **신뢰 범위**: 신뢰할 수 없는 외부 기여 빌드에 원격 캐시 쓰기 자격 증명을 주지 않는다. 산출물과 로그에 비밀 값이 들어가지 않게 하고, 필요하면 원격 캐시 서명 검증을 사용한다.

배포는 다르게 취급합니다. 지난 실행의 성공 로그를 복원한다고 해서 새 서버에 파일이 올라가지는 않습니다. 배포 태스크에는 `cache: false`를 지정하고, 실제 배포 여부는 CI의 권한과 승인 조건으로 제어해야 합니다. 캐시를 꺼도 선택 범위에서 제외된 태스크가 저절로 실행되지는 않습니다.

이번 실험은 상태마다 한 번씩만 실행했습니다. 명령 시작 비용이 눈에 띄는 작은 예제라서 338 ms와 14 ms의 비율을 다른 프로젝트에 적용할 근거는 없습니다. 대신 쇼핑몰 한 줄을 바꾼 날 빌드가 느려졌다면, 실행 요약에서 관리자 작업이 선택됐는지, 키가 달라졌는지, 같은 키인데 결과를 찾지 못했는지 순서대로 좁혀 볼 수 있습니다.

---

## 5. Reference

- [LINE Engineering - 2022년 UVP 모노레포와 Turborepo 적용 사례](https://engineering.linecorp.com/ko/blog/monorepo-with-turborepo)
- [npm CLI - Workspaces](https://docs.npmjs.com/cli/v11/using-npm/workspaces/)
- [Turborepo - Package and Task Graphs](https://turborepo.dev/docs/core-concepts/package-and-task-graph)
- [Turborepo - Configuring tasks](https://turborepo.dev/docs/crafting-your-repository/configuring-tasks)
- [Turborepo - Caching](https://turborepo.dev/docs/crafting-your-repository/caching)
- [Turborepo - run](https://turborepo.dev/docs/reference/run)
- [Turborepo - Using environment variables](https://turborepo.dev/docs/crafting-your-repository/using-environment-variables)
- [Turborepo - Constructing CI](https://turborepo.dev/docs/crafting-your-repository/constructing-ci)
- [Turborepo - Remote Caching](https://turborepo.dev/docs/core-concepts/remote-caching)

> **궁금하신 점이나 추가해야 할 부분은 댓글이나 아래의 링크를 통해 문의해주세요.**  
> **Written with [KKamJi](https://www.linkedin.com/in/taejikim/)**  
{: .prompt-info}
