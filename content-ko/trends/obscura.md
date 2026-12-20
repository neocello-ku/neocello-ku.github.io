---
title: "Obscura: Chrome 없이 도는 에이전트용 헤드리스 브라우저"
date: "2026-12-21"
description: "Chromium 없는 가벼운 엔진은 Lightpanda가 먼저 했고, 새로운 쪽은 Apache-2.0 한 묶음입니다. 메모리 절감(독립 측정 약 1/8)은 맞지만, 속도 10배는 자체 시험 페이지 값이고 실제 사이트에서는 Chrome보다 느렸습니다. Playwright 코드를 그대로 쓴다는 말과 봇 탐지 회피는 과장입니다."
tags:
  - "AI 에이전트"
  - "X 게시물"
source: "https://x.com/jiege2288/status/2134600195836973215"
repo: "https://github.com/h4ckf0r0day/obscura"
lang: "ko"
---

![[obscura.mp4]]

[원문](https://x.com/jiege2288/status/2134600195836973215) · [레포](https://github.com/h4ckf0r0day/obscura) · [English](https://neocello-ku.github.io/trends/obscura)

## 요약

Obscura는 Rust와 V8로 만든 헤드리스 브라우저 엔진입니다. 2026년 4월에 나왔고 이 X 글은 v0.2.9 시점의 재소개입니다. Chrome 대신 전용 엔진을 쓰는 흐름에서, Lightpanda 다음 선택지입니다.

결론은 이렇습니다. 기법은 새롭지 않고 라이선스와 묶음이 새롭습니다. 게시물 숫자는 자체 시험 페이지 기준이고 실제 사이트에서는 Chrome보다 느렸습니다. 용어가 낯설면, 아래 '처음이라면' 섹션부터 읽으세요.

## 흐름 속 위치: 왜 지금 이 이야기인가

AI 에이전트가 웹을 쓰는 일이 늘었습니다. 에이전트는 보통 Playwright로 헤드리스 Chrome을 띄웁니다. Chrome은 사람용 브라우저라서 세션 하나에 수백 MB를 씁니다.

그래서 에이전트 전용 엔진이 나오기 시작했습니다. Chrome의 화면 기능을 빼고 읽기와 조작에 필요한 부분만 남깁니다. 아래 타임라인이 그 흐름입니다.

```mermaid
%%{init: {'themeVariables': {'cScale0': '#2F6FDB', 'cScaleLabel0': '#FFFFFF', 'cScale1': '#11806F', 'cScaleLabel1': '#FFFFFF', 'cScale2': '#5B6878', 'cScaleLabel2': '#FFFFFF', 'cScale3': '#2F6FDB', 'cScaleLabel3': '#FFFFFF', 'cScale4': '#11806F', 'cScaleLabel4': '#FFFFFF', 'cScale5': '#5B6878', 'cScaleLabel5': '#FFFFFF', 'cScale6': '#2F6FDB', 'cScaleLabel6': '#FFFFFF', 'cScale7': '#11806F', 'cScaleLabel7': '#FFFFFF', 'cScale8': '#5B6878', 'cScaleLabel8': '#FFFFFF', 'cScale9': '#2F6FDB', 'cScaleLabel9': '#FFFFFF', 'cScale10': '#11806F', 'cScaleLabel10': '#FFFFFF', 'cScale11': '#5B6878', 'cScaleLabel11': '#FFFFFF'}}}%%
timeline
  2010년 12월 : PhantomJS (WebKit 헤드리스)
  2017년 5월 : Puppeteer (CDP로 Chrome 조종)
  2019년 11월 : Playwright (여러 브라우저, 한 API)
  2024년 7월 : Lightpanda (Chromium 없는 AI용 엔진, AGPL)
  2026년 4월 : Obscura 공개 (Rust + V8, Apache-2.0)
  2026년 8월 : Cloudflare Kitesurf (첫 시제품이 Obscura 이식)
  2026년 12월 : Obscura v0.2.9와 이 X 글
```

이 X 글은 마지막 단계에 있습니다. 새 출시가 아니라 별 4만 개를 넘긴 프로젝트를 다시 소개하는 글입니다.

트렌드 노트에서 이어지는 지난 글은 셋입니다.

| 지난 노트 | 날짜 | 이어지는 점 |
| --- | --- | --- |
| OpenAI dots: 상시 대기 에이전트가 요금제에 들어왔습니다 | 2026-10-06 | 브라우저를 조작하는 에이전트 |
| AX: 에이전트 한 개를 YAML 한 장으로 선언하기 | 2026-10-17 | 에이전트를 돌리는 바탕 |
| Strix: AI 에이전트 팀이 내 앱을 직접 공격해 보는 오픈소스 도구 | 2026-11-08 | 샌드박스 안에서 브라우저를 쓰는 에이전트 |

Obscura는 이 바탕 중 브라우저 칸을 가볍게 바꾸려는 시도입니다.

### 이 기술은 무엇이 새로운가

| 무엇 | 새로운 정도 | 이유 |
| --- | --- | --- |
| Chromium 없는 가벼운 엔진 (기법) | 낮음 | PhantomJS부터 있던 발상입니다. AI용으로는 Lightpanda가 2024년에 먼저 했습니다. |
| Apache-2.0 한 묶음: CDP + MCP + 은신 + 렌더링 (제품) | 중간 | Lightpanda는 AGPL이라 서비스에 넣기 부담스럽습니다. Obscura는 같은 자리를 Apache-2.0으로 채웁니다. |
| 기존 Playwright 코드 재사용 (인프라) | 중간 | 연결 주소만 바꾸는 길을 열었습니다. 다만 호환은 부분적입니다. |

정리하면, Obscura는 새 발명이 아닙니다. 이미 있던 발상을 쓰기 쉬운 라이선스와 도구 묶음으로 낸 제품입니다. Cloudflare가 출발점으로 삼았다는 점이 이 묶음의 쓸모를 보여 줍니다.

## 처음이라면: 이게 무슨 이야기인가요

### 화면 없는 브라우저

평소 쓰는 Chrome을 떠올려 보세요. 주소를 넣으면 페이지를 받고 스크립트를 돌리고 화면에 그립니다. 헤드리스 브라우저는 마지막 단계인 화면 표시를 하지 않습니다.

대신 프로그램이 브라우저를 조종합니다. 페이지를 열고 버튼을 누르고 글을 읽어 옵니다. AI 에이전트가 웹을 쓸 때 이 방식을 씁니다.

### 관광버스와 오토바이

헤드리스 Chrome은 관광버스와 같습니다. 좌석, 에어컨, 안내 방송까지 다 싣고 다닙니다. 손님이 한 명이어도 버스 전체가 움직입니다.

Obscura는 배달 오토바이와 같습니다. 짐칸 하나만 있고 빨리 출발합니다. 대신 큰 짐이나 까다로운 길에서는 버스보다 못할 수 있습니다.

### 왜 좋은가

- 세션 하나가 쓰는 메모리가 적습니다. 같은 서버에 세션을 더 많이 띄울 수 있습니다.
- 프로그램 하나로 시작합니다. Chrome이나 Node.js를 따로 설치하지 않습니다.
- Apache-2.0이라서 회사 서비스에 넣어도 공개 의무가 없습니다.

### 이런 곳에 씁니다

- 웹 페이지 여러 개에서 글이나 링크를 뽑기
- AI 에이전트에게 웹 페이지를 Markdown으로 읽혀 주기
- 기존 Playwright 스크립트를 더 가벼운 엔진에서 돌려 보기

### 이 글에 나오는 이름들

| 용어 | 쉬운 뜻 |
| --- | --- |
| 헤드리스 브라우저 | 화면 없이 프로그램이 조종하는 브라우저. |
| V8 | Chrome이 JavaScript를 실행할 때 쓰는 엔진. Obscura도 이것을 씁니다. |
| CDP | Chrome DevTools Protocol. 프로그램이 브라우저를 조종하는 통신 규칙. |
| Playwright, Puppeteer | CDP로 브라우저를 조종하는 라이브러리. |
| MCP | AI 에이전트가 외부 도구를 쓰는 규격. |
| 은신 모드 | 봇 탐지를 피하려고 브라우저 흔적을 바꾸는 기능. Obscura의 `--stealth`. |
| 지문 | 사이트가 화면 크기, GPU, 글꼴로 브라우저를 알아보는 정보. |
| 냉시작 | 프로그램을 새로 켜서 첫 페이지를 받을 때까지 걸리는 시간. |

## 동작 방식

Obscura는 Chrome의 일부만 다시 만듭니다. HTML을 읽고 V8로 스크립트를 돌리고 결과를 내보냅니다. 렌더링 빌드는 CPU로 화면을 그려서 스크린샷과 PDF를 만듭니다.

```mermaid
flowchart LR
  A["에이전트 / 스크립트"] -->|CDP| S["obscura serve"]
  A -->|MCP| M["obscura mcp"]
  C["명령 한 줄"] --> F["obscura fetch / scrape"]
  S --> E["엔진: HTML 파서 + V8 + 네트워크"]
  M --> E
  F --> E
  E --> R["렌더링 빌드: CPU로 그리기"]
  E --> O1["HTML / 글 / 링크 / Markdown"]
  R --> O2["스크린샷 / PDF"]
```

빌드는 네 가지입니다. 렌더링 여부와 은신 여부로 나뉩니다. 기본 아카이브는 렌더링이 있고 은신은 없습니다.

| 아카이브 이름 끝 | 렌더링 | 은신 |
| --- | --- | --- |
| 없음 | 예 | 아니요 |
| `-stealth` | 예 | 예 |
| `-no-render` | 아니요 | 아니요 |
| `-no-render-stealth` | 아니요 | 예 |

## 준비물·실행

### 준비물

| 항목 | 요구 사항 |
| --- | --- |
| 운영체제 | Linux(glibc 2.35 이상), macOS, Windows x86_64 |
| GPU | 필요 없습니다. 렌더링은 CPU로 합니다. |
| 메모리·CPU | README에 없습니다. 운영 문서 예시는 프로세스당 4GB 상한입니다. |
| 소스 빌드 | Rust stable. 첫 빌드에 약 5분이 걸립니다. |

### 1단계. 바이너리를 받으세요

```bash
curl -LO https://github.com/h4ckf0r0day/obscura/releases/latest/download/obscura-x86_64-linux.tar.gz
tar xzf obscura-x86_64-linux.tar.gz
./obscura fetch https://example.com --eval "document.title"
```

페이지 제목이 나오면 설치가 끝났습니다. 압축 안에는 `obscura`와 `obscura-worker`가 있습니다. 두 파일을 같은 폴더에 두세요.

### 2단계. 페이지에서 글을 뽑으세요

```bash
obscura fetch https://example.com --dump links
obscura fetch https://example.com --dump text --output page.txt
obscura fetch https://example.com --wait-until networkidle0
```

`--dump`는 `html`, `text`, `links`, `markdown`, `assets`, `original` 중 하나입니다. 동적 페이지는 `--wait-until networkidle0`으로 기다립니다.

### 3단계. 여러 페이지를 한꺼번에 받으세요

```bash
obscura scrape url1 url2 url3 ... \
  --concurrency 25 \
  --eval "document.querySelector('h1').textContent" \
  --format json
```

결과는 입력 순서대로 나옵니다. 기본 동시 작업 수는 10입니다.

### 4단계. Playwright를 붙이세요

먼저 CDP 서버를 켜세요.

```bash
obscura serve --port 9222
```

Playwright에서는 `connectOverCDP`를 쓰세요. `connect`는 Playwright 자체 규칙이라 Obscura가 받지 않습니다.

```javascript
import { chromium } from 'playwright-core';

const browser = await chromium.connectOverCDP({ endpointURL: 'ws://127.0.0.1:9222' });
const page = await browser.newContext().then(ctx => ctx.newPage());
await page.goto('https://en.wikipedia.org/wiki/Web_scraping');
console.log(await page.title());
await browser.close();
```

### 5단계. AI 에이전트에 MCP로 붙이세요

```bash
obscura mcp
```

Claude Desktop 같은 MCP 클라이언트 설정에 `"command": "obscura", "args": ["mcp"]`를 넣으세요. 도구는 `browser_navigate`, `browser_snapshot`, `browser_click` 등 14개입니다.

### 주의할 점

- 로컬 개발 서버를 열려면, `--allow-private-network`를 붙이세요. 사설 IP는 기본으로 막혀 있습니다.
- Docker로 띄우면, `OBSCURA_CDP_TOKEN`을 정하세요. 포트는 `127.0.0.1`에만 여세요.
- 은신 모드를 쓰기 전에, 대상 사이트의 약관을 확인하세요.

## 팩트체크

| 게시물의 주장 | 확인 결과 | 판정 |
| --- | --- | --- |
| GitHub 별 4만 800개 | 2026-12-21 기준 42,228개입니다. | 일치 |
| Cloudflare Kitesurf 첫 시제품이 이것을 옮긴 것 | Cloudflare 블로그는 "처음 영감"이라고 썼습니다. Workers로 옮기려다 자체 구조로 갔습니다. | 일치 (출발점일 뿐) |
| 메모리 약 30MB, Chrome의 1/10 미만 | 30MB는 렌더링 없는 시험 페이지의 자체 측정입니다. 자체 수치로도 27MB 대 190MB, 약 1/7입니다. | 과장 |
| 냉시작 50ms 이내 | README에 없습니다. 독립 측정은 첫 페이지까지 146ms(Chrome 340ms)였습니다. | 근거 없음 |
| Docker 이미지 57MB | README의 압축 크기와 같습니다. | 일치 |
| 정적 HTML 51ms, JS 페이지 84ms (Chrome은 10배) | README 표와 같습니다. 자체 시험 페이지 값입니다. 실제 페이지 98개에서는 중앙값 5.2초로, Chrome 2.1초보다 느렸습니다. | 조건부 |
| 작은 서버에서 격리 세션 수천 개 | 수천 개를 잰 기록이 없습니다. 자체 측정은 작업자 8개까지입니다. | 근거 없음 |
| 은신: BoringSSL, 지문 무작위화, 추적 도메인 3,520개 차단 | README에 있습니다. 다만 `-stealth` 빌드가 따로 필요합니다. | 일치 (별도 빌드) |
| (함의) 봇 탐지를 넘는다 | 문서가 Cloudflare 챌린지와 CAPTCHA는 못 넘는다고 밝힙니다. 독립 시험은 5곳 중 2곳 통과였습니다(Chrome 3곳). | 과장 |
| Playwright·Puppeteer 코드를 고칠 필요 없다 | CDP는 있습니다. 독립 시험에서 Playwright 17개 중 10개만 통과했습니다. | 과장 |
| 스크린샷·PDF·Markdown | 렌더링 빌드에 있습니다. PDF는 이미지라서 글자를 선택할 수 없습니다. | 일치 (PDF 제한) |
| Apache 2.0 무료 | LICENSE가 Apache-2.0입니다. | 일치 |

### 같은 시기 독립 측정과 대조

게시물의 속도 숫자는 모두 프로젝트 자체 측정입니다. 대부분 렌더링 없는 시험 페이지에서 쟀습니다. 같은 시기 독립 측정 두 건과 비교했습니다.

jacar.es 측정(2026-09-28, Obscura 0.2.3)은 메모리 차이를 확인했습니다. 세션 8개에서 Obscura는 132MiB, Chrome은 1,038MiB였습니다. 약 1/8입니다.

같은 측정에서 실제 페이지는 다섯 곳 모두 Chrome보다 느렸습니다. GitHub 레포 페이지는 3,600ms 대 477ms였습니다. 위키백과 문서는 1,400ms 대 447ms였습니다.

호환성도 차이가 났습니다. Playwright 시험 17개 중 Chrome은 17개, Obscura는 10개를 통과했습니다. Shadow DOM 클릭은 오류 없이 실패했습니다. 측정자는 "방향은 맞고 배수는 아니다"라고 결론지었습니다.

GoLogin 측정(2026-11, Obscura 0.2.6)은 렌더링 빌드를 쟀습니다. 실제 페이지 30개에서 피크 메모리는 378MB였습니다. 렌더링 없는 빌드는 137MB였습니다. GoLogin은 브라우저 프로필을 파는 회사라서 이해관계가 있습니다.

정리하면, 메모리를 적게 쓴다는 주장은 맞습니다. 속도 10배는 시험 페이지에서만 맞습니다. "코드를 안 고쳐도 된다"는 과장입니다.

## 언제 무엇을 쓰나

| 상황 | 쓸 것 |
| --- | --- |
| 많은 페이지에서 글·링크만 뽑는다 | Obscura (`scrape`, `--dump`) |
| 에이전트가 클릭·입력·선택을 한다 | 헤드리스 Chrome. Obscura를 쓰면 동작마다 결과를 확인 |
| 서비스에 넣고 라이선스가 중요하다 | Obscura (Apache-2.0). Lightpanda는 AGPL |
| 화면을 정확히 찍어야 한다 | 헤드리스 Chrome. Obscura 렌더링은 Chromium과 다를 수 있음 |
| 서버를 직접 운영하기 싫다 | Cloudflare Browser Run(Kitesurf) 같은 호스팅 브라우저 |

## 출처

- [원래 X 게시물 (jiege2288, 2026-12-20)](https://x.com/jiege2288/status/2134600195836973215)
- [Obscura GitHub 저장소](https://github.com/h4ckf0r0day/obscura)
- [Obscura 자체 벤치마크](https://github.com/h4ckf0r0day/obscura-benchmark)
- [Obscura 문서: Playwright와 함께 쓰기](https://github.com/h4ckf0r0day/obscura/blob/main/docs/Use-with-Playwright.md)
- [Cloudflare 블로그: Introducing Kitesurf (2026-08-06)](https://blog.cloudflare.com/kitesurf/)
- [jacar.es: Lightpanda vs Obscura 벤치마크 (2026-10-21)](https://jacar.es/en/lightpanda-vs-obscura-headless-browser-benchmark/)
- [GoLogin: Obscura 리뷰 (2026-11-12)](https://gologin.com/blog/obscura-review/)
- [wavect.io: Obscura 분석 (2026-09-02)](https://wavect.io/blog/obscura-rust-browser-ai-agents/)
- [Lightpanda GitHub 저장소](https://github.com/lightpanda-io/browser)

## 이어지는 글

- [[trends/strix|Strix: AI 에이전트 팀이 내 앱을 직접 공격해 보는 오픈소스 도구]]
- [[trends/google-ax|AX: 에이전트 한 개를 YAML 한 장으로 선언하기]]
- [[trends/openai-dots|OpenAI dots: 상시 대기 에이전트가 요금제에 들어왔습니다]]

