> **v2 업데이트:** 수집 오류 수정과 NVD 당일 CVE·CVSS 기능이 추가되었습니다. 기존 설치자는 [UPGRADE.md](UPGRADE.md) 또는 `UPGRADE.html`을 먼저 확인하세요.

# AI · Security Daily Digest

국내외 AI·보안·신기술 기사와 국내 대학생 대상 해커톤·대회·행사 공고를 모아 OpenAI로 한국어 요약을 작성하고, GitHub Pages에 날짜별 HTML 보고서로 게시합니다. 화면은 HTML·CSS·JavaScript, 수집·생성은 Python, 예약 실행은 GitHub Actions입니다.

**처음 설치하시면 [SETUP.md](SETUP.md)를 순서대로 따라 하세요. 브라우저용 안내서는 [SETUP.html](SETUP.html)입니다.**

## 동작

```text
KST 05:07 / 12:07 / 18:07 예약 수집 시작(목표 공개 06:00 / 13:00 / 19:00) 또는 수동 실행
  → news-state 브랜치에서 이전 데이터 복구
  → 국내외 RSS·허용된 기사/행사 목록·GitHub Trending 수집
  → URL/제목 중복 제거 + RSS·목록·NVD 후보 근거 확보
  → GPT-6.1 Sol(medium)로 의미 중복과 중요도 판단, 카테고리별 하루 최대 40건 선정
  → 어제 00시~현재의 일반 기사와 행사 중 발행시각순 최신 40건 별도 확인과 중복 정리
  → 선정 기사만 본문 확보·한국어 요약, 선정 대표 CVE만 번역
  → 최종 선정 기사에서 OpenAI HOT 10 선정
  → 최근 5일 HTML 재생성
  → news-state 저장 + public/만 목표 시각 이후 GitHub Pages 배포
```

HTML 자체를 모델에게 맡기지 않습니다. OpenAI는 엄격한 스키마의 구조화 JSON을 반환하고 Python 템플릿이 이를 안전하게 HTML로 바꿉니다. 새 후보와 오늘의 기존 후보를 다시 평가하므로 오후의 중요한 이슈가 오전 선정을 대체할 수 있습니다. HOT은 최종 선정 기사에서 최대 10건을 고릅니다.

AI, 보안, 신기술, 행사, GitHub 각 분야와 CVE는 **하루 총 40건 이내**입니다. GPT-6.1 Sol가 사회적 파급력, 화제성, 이슈성을 같은 비중으로 평가하고 근거가 약한 인기도를 만들지 않도록 요청합니다. 논문은 신기술, 행사 공고는 행사, Trending 저장소는 GitHub로 코드가 확정합니다. 모델이 고른 중요도 순서와 의미 중복 판단을 유지하고, 고정 분류를 적용한 뒤 각 분야의 첫 40건만 남깁니다. 모델이 AI 논문을 AI로 분류해도 이 고정 분류 규칙 때문에 배치 전체를 중단하지 않습니다. 같은 사건의 여러 기사, 같은 제품의 같은 문제를 설명하는 CVE는 대표 항목으로 묶습니다. 같은 라이브러리라도 독립적인 취약점은 별도 선정할 수 있으며 관련 CVE ID, 원문 링크와 공식 CVSS는 보존합니다. 적격 후보가 부족하면 40건을 억지로 채우지 않습니다. 이 정책 도입 전 과거 보고서는 기존 자료로 표시합니다.

## 구현한 기능

| 항목 | 동작 |
|---|---|
| 첫 화면 | 최근 5일 보고서를 최신순으로 표시 |
| 일별 보고서 | `reports/YYYY-MM-DD.html` 한 개를 하루 세 번 재선정하고 갱신, 분야별 총 40건 이내 |
| 분류 | HOT / 최신 / AI / 보안 / CVE / 신기술·논문 / 대회·행사 / GitHub 인기 |
| 최신 | 전체 수집 후보에서 발행시각이 최신인 일반 기사와 행사 최대 40건을 별도 선정. 논문, CVE, 발행시각 없는 항목 제외 |
| 카드 | 한국어 제목, 요약, 발생 배경, 출처, 시각, 원문 링크, 요약 근거 범위 |
| HOT | 최종 선정 기사에서 OpenAI가 중요도순 최대 10개 선정. 분야별 카드와 중복 표시 |
| GitHub | OpenAI 중요도순 최대 40건. 한 번의 Trending 수집은 최대 25건이며 관측된 `stars today`도 표시 |
| 중복 처리 | URL·동일 제목 중복 억제 + OpenAI 의미 중복·CVE 문제 단위 대표 선정 |
| 실패 처리 | 보류 목록, 수집원별 오류와 수집 제외 사유, 이전 보고서 보존, HOT 재선정 실패 표시 |
| 비용 제어 | 신규 기사 중심 요약, 저장소 설명 캐시, 호출 간격, 재시도 포함 실행당 호출 상한 |
| 모바일 | 좁은 커버 화면 1열, 내부 화면 조건에서 2열, 회전·분할 화면에 반응 |
| 편의 기능 | 분야 이동, 읽기 진행률, 배경과 접힌 상세까지 검색, 이 브라우저 저장, 공유 |
| 보관 | 한국시간 오늘 포함 5개 날짜만 현재 사이트와 최신 상태에 유지 |

처리할 적격 이슈가 부족하거나 API가 실패하면 HOT을 가짜 기사로 10개까지 채우지 않습니다. 충분한 서로 다른 이슈가 있으면 10개, 부족하면 실제 개수와 사유를 표시합니다.

## 포함한 수집원

`config/sources.json`에는 27개 수집원이 등록되어 있으며 25개를 사용하고 2개는 제외합니다. GitHub Trending은 별도 수집원입니다. 이번 개편에서 보안 수집원 10개를 추가했습니다.

| 지역 | 수집원 |
|---|---|
| 국내 뉴스 | AI타임스, 데일리시큐, 전자신문, 보안뉴스 |
| 국내 보안 연구 추가 | AhnLab ASEC, 이스트시큐리티 |
| 국내 대회/행사 | 위비티 대학생 SW 공모전, 콘테스트코리아 과학/IT |
| 해외 AI | OpenAI, Google AI, Hugging Face |
| 해외 보안 | The Hacker News, BleepingComputer, SecurityWeek, Krebs on Security |
| 해외 보안 추가 | Microsoft Security, Cisco Talos, Unit 42, ESET WeLiveSecurity, Wordfence, Rapid7, SANS ISC, CERT/CC |
| 논문 | arXiv cs.AI, arXiv cs.CR |
| 저장소 | GitHub Trending |
| 수집 제외 | GeekNews: RSS의 외부 호스트 이동과 자동 접근 제한. 데이콘: AWS WAF의 빈 202 challenge 응답 |

이는 **설정한 수집원 목록**입니다. 모든 사이트의 실시간 접근 성공을 보장하거나 인터넷 전체 기사를 수집한다는 의미가 아닙니다. 사이트 정책·RSS 주소·HTML 구조·Actions IP 차단에 따라 일부가 실패할 수 있습니다. 수집 실패는 숨기지 않고 사이트에 표시합니다. `python -m digest --check-sources`로 사용 환경에서 확인할 수 있습니다.

보안뉴스는 RSS 주소 대신 기사 목록 HTML 어댑터를 사용합니다. The Hacker News는 HTML, 뉴스 사이트맵, RSS 순서로 확인합니다. 추가한 보안 수집원 10개는 RSS/Atom 제공문을 사용하고 본문을 별도로 요청하지 않습니다. 본문 수집이 제한되면 충분한 RSS 제공문으로 요약하고, 제목만 있는 자료는 근거가 부족하므로 보류합니다. 논문은 PDF 전체가 아닌 RSS 초록을 요약합니다.

제외한 수집원에는 요청하지 않으며 화면에 제외 사유를 표시합니다. 수집 제외는 성공이나 일시 오류와 구분합니다. 외부 사이트의 장애가 영구히 사라진다고 보장할 수는 없으므로 WAF 차단, 빈 202 응답, robots 제한, HTTP 오류, 파싱 오류를 구분해 운영자가 원인을 확인할 수 있게 합니다. 허용된 공식 수집 경로가 확인되기 전에는 제외한 수집원을 다시 켜지 않습니다.

## 기본 설정

`config/settings.json`에서 변경합니다.

| 설정 | 기본값 | 의미 |
|---|---:|---|
| `keep_days` | 5 | 오늘을 포함한 KST 달력 날짜 수 |
| `news_date_window` | `previous_day_to_now` | KST 어제 00:00부터 실제 수집 시각까지 발행된 기사·논문·공고 |
| `latest_enabled` | true | 중요도 분야와 독립적인 최신 기사 목록 |
| `latest_daily_limit` | 40 | 최신 목록 전체 최대 40건 |
| `publication_probe_max_items` | 20 | 발행일 미상 목록의 본문 메타 확인 상한. 확인 실패는 6시간 뒤 재시도 |
| `summary_model` | `gpt-6.1-sol` | 번역, 요약, 분류 |
| `hot_model` | `gpt-6.1-sol` | HOT 선정 |
| `curation_model` | `gpt-6.1-sol` | 뉴스, 최신, CVE 중복 판단과 선정 |
| `reasoning_effort` | `medium` | OpenAI 요청의 기본 추론 강도 |
| `category_daily_limit` | 40 | 분야별 하루 최종 게시 상한. 최대 40 |
| `batch_size` | 6 | 요약 요청 한 번에 보내는 기사 수 |
| `max_new_articles_per_run` | 0 | 선정분의 신규 요약 수 별도 제한 없음. 하루 게시 상한은 별개 |
| `max_api_calls_per_run` | 80 | 선별·요약·CVE·HOT·재시도 포함 요청 수 상한 |
| `api_interval_seconds` | 10 | 요청 시작 사이의 최소 간격 |
| `max_input_chars_per_article` | 6000 | 기사당 모델에 보내는 최대 글자 수 |
| `fetch_article_body` | true | 허용된 경우 본문 일부 확보 |
| `github_max_items` | 25 | Trending 화면에서 읽는 최대 저장소 수 |

요약, 번역, 최신 검증, 중요도와 중복 판단, HOT 선정의 신규 요청은 모두 `gpt-6.1-sol`, `reasoning_effort: medium`을 사용합니다. 뉴스 후보 선별은 `medium`으로 고정하고 나머지 요청은 설정 파일의 값을 따릅니다. 요약과 HOT 모델은 저장소 Variables의 `OPENAI_MODEL`, `OPENAI_HOT_MODEL`로 덮어쓸 수 있으므로 기존 값이 남아 있다면 `gpt-6.1-sol`로 맞춰야 합니다. 로그에는 최종 모델명과 추론 강도를 남깁니다. 401 인증 실패는 게시를 중단합니다. OpenAI 대시보드에서 키와 프로젝트 권한을 확인해 저장소 `OPENAI_API_KEY` Secret을 교체하고, Actions의 `mode: check-api`로 설정된 모델 연결을 검사할 수 있습니다. 이 진단은 수집, 상태 저장, 배포를 하지 않지만 OpenAI 호출은 발생합니다. 429는 요청 속도 제한과 크레딧 또는 결제 한도 부족을 구분하며, 후자는 반복 요청으로 해결하지 않습니다. 모델 제공 여부와 사용 한도는 사용 프로젝트에서 확인해야 합니다. 호출 수 제한은 **금액의 절대 상한이 아닙니다**. 실제 비용과 처리 시간은 사용량과 실행 로그에서 확인하세요.

공식 문서: [GPT-6.1 Sol](https://developers.openai.com/api/docs/models/gpt-6.1-sol), [Structured Outputs](https://developers.openai.com/api/docs/guides/structured-outputs).

기사·논문·공고의 발행 범위는 **한국시간 어제 00:00부터 마지막 수집 시각까지**입니다. 전전날 기사와 미래 시각은 제외합니다. 전날 이미 처리한 기사도 유효한 발행 범위 안에서는 오늘 후보에 포함하고 기존 요약을 재사용합니다. RSS의 수정 시각이나 수집 시각을 원래 발행 시각으로 바꾸지 않습니다. 발행일 미상은 원문 메타를 확인하며, 확인되지 않으면 ‘최신’에서 제외하고 일반 분야 카드에는 시각 미제공을 표시합니다. CVE는 NVD 공개 날짜별로, GitHub는 당일 Trending 관측값으로 처리합니다.

‘최신’은 기존 중요도 분야의 선정 여부와 관계없이 전체 적격 후보 중 가장 최근 발행된 40건을 OpenAI에 보내 관련성, 행사 마감, 의미 중복을 확인합니다. 중복이면 가장 최근 기사를 대표로 남기며 중요도순으로 재정렬하지 않습니다. 제거되거나 보류된 항목 때문에 40건 미만일 수 있습니다. 기존 분야와 겹치는 기사는 한 번만 요약하며 보고서 총 이슈 수는 ID 합집합으로 셉니다. HOT은 중요도 분야의 기사에서 선정합니다.

새 기사와 CVE 요약에는 원문 근거가 있는 경우에만 최대 160자의 `background_ko`를 넣어 발생 원인이나 배경을 짧게 설명합니다. 원문에 근거가 없으면 그 사실을 표시하며 원인을 추측하지 않습니다. 과거 요약은 그대로 재사용하므로 이 필드가 없는 기존 카드에는 배경을 표시하지 않고 일괄 재요약도 하지 않습니다. 선정 이유와 발생 배경은 별개입니다.

선정되었으나 요약이 보류된 기사는 다음 실행에서 재시도하지만, 어제~현재 발행 범위나 5일 보관 범위를 벗어나면 처리 대상에서 빠집니다. 후보의 짧은 근거와 기존 요약을 보존하여 재평가합니다. 수집은 하루 세 번의 배치이므로 마지막 수집 이후 올라온 기사는 다음 수집에서 반영됩니다.

선별 후보는 한 요청에 최대 400건씩 심사하고, 추론을 포함한 출력 상한 32,768 토큰과 `medium` 추론 강도를 사용합니다. 각 400건 묶음의 중간 결과는 다섯 분야 합계 최대 200건으로 줄이며 후보 수가 줄지 않는 반복은 중단합니다. 호출 예산 계산과 실제 선별이 같은 분할 크기를 사용합니다. 확인된 토큰 한도 초과는 기존 재시도 횟수 안에서 출력 여유를 늘려 재요청합니다. 미완성 JSON은 게시에 사용하지 않으며, 401, 안전 차단, 원인 불명 오류는 무조건 반복하지 않습니다. Actions `mode: check-curation`은 `news-state`의 최신 날짜 후보 전체를 읽어 실제 규모의 선별을 검사합니다. 상태 저장, 기사 수집, Pages 배포는 수행하지 않지만 OpenAI 요청은 발생합니다. 로컬에서는 `python -m digest --check-curation --state-dir state`로 같은 검사를 실행합니다.

## 폴더 구조

```text
ai-security-digest/
├── .github/workflows/
│   ├── update-news.yml       # 예약·수동 실행, 상태 보존, Pages 배포
│   └── test.yml              # 코드·브라우저 테스트
├── assets/
│   ├── style.css            # 첨부 디자인 기반, 폴드 반응형
│   ├── app.js               # 검색·저장·공유·진행률
│   └── favicon.svg
├── config/
│   ├── settings.json        # 모델·요청 제한 등
│   └── sources.json         # 국내외 수집원
├── digest/
│   ├── __main__.py          # 실행 명령
│   ├── common.py            # KST·URL·파일 처리
│   ├── network.py           # robots·호스트 제한·네트워크 요청
│   ├── sources.py           # RSS/HTML/Trending 해석
│   ├── openai_client.py     # OpenAI Responses + JSON 검증
│   ├── pipeline.py          # 누적·중복·재시도·HOT·보관
│   └── render.py            # 정적 HTML 생성
├── templates/
│   ├── base.html            # 공통 머리글·하단 메뉴
│   ├── index.html           # 보고서 목록
│   ├── report.html          # 보고서 양식
│   ├── macros.html          # 카드·갱신 현황
│   ├── icons.html
│   └── not-found.html
├── scripts/state_branch.py # news-state 복구·저장
├── tests/                   # 외부 접속 없는 검증 자료 포함
├── docs/
│   ├── DESIGN.md            # 폴드 CSS 설명
│   ├── OPERATIONS.md        # 보관·오류·보안·제약
│   └── TESTING.md            # 검증 범위와 미검증 항목
├── public/                  # 실제 배포 대상. 초기에는 빈 목록
├── requirements.txt
├── requirements-dev.txt
├── .env.example             # 변수 이름 예시. 실제 키 없음
├── .gitignore
├── README.md
├── SETUP.md                 # 처음부터 배포하기
└── SETUP.html               # 같은 안내서의 브라우저용 버전
```

`state/`는 실행 중 생기는 디렉터리이므로 배포 ZIP에는 없습니다. Actions에서는 별도 `news-state` 브랜치의 `state.json`을 worktree로 연결합니다. `main`에는 프로그램, `news-state`에는 수집 상태를 보관하고, Pages에는 `public/`의 HTML·CSS·JS만 올립니다.

## 로컬에서 화면만 확인

```bash
python -m pip install -r requirements.txt
python -m digest --build-only
python -m http.server 8000 --directory public
```

브라우저에서 `http://localhost:8000`을 엽니다. 수집 전에는 빈 목록이 정상입니다. 파일을 열거나 화면을 새로고침하는 것만으로 OpenAI 요청이 발생하지 않습니다.

## 테스트

```bash
python -m pip install -r requirements-dev.txt
python -m pytest -q
python -m playwright install chromium
python tests/browser_check.py
```

테스트 데이터에는 실제 뉴스가 아니라는 표시가 있으며 `public/`에 게시되지 않습니다. 이 전달본의 실제 검증 범위는 [docs/TESTING.md](docs/TESTING.md)를 참고하세요.

## 운영 전 확인할 사항

예약 수집은 공개 목표보다 53분 먼저 시작하고 배포 작업은 목표 시각까지 대기합니다. 관측된 GitHub 예약 지연이 수 시간에 달해, 정시성이 필요하면 [외부 예약 호출 설정](SETUP.md#10-하루-세-번-자동화-확인하기)을 사용하세요. 자료 기준 시각은 실제 수집 시각입니다. GitHub 예약 실행·배포·Pages 반영이 지연되거나 누락될 수 있어 정확한 정시 공개는 보장하지 않습니다. 5일이 지난 콘텐츠는 다음 성공한 생성·배포에서 서버에서 제거됩니다. **Git 커밋 이력, 과거 아티팩트, 별도 백업까지 영구 삭제하는 기능은 아닙니다.** 공개 저장소의 `news-state` 브랜치도 공개됩니다. 웹페이지 전체 HTML은 저장하지 않지만, 보류 항목의 RSS 제공문(기본 최대 6,000자)·URL과 완료된 요약은 저장됩니다.

출처의 지시문을 신뢰하지 않는 데이터로 취급하고 모델 출력은 검증·이스케이프합니다. 그렇더라도 번역·요약의 오류를 완전히 제거하지 못합니다. 보안 패치·정책·수치 등 중요한 판단은 원문으로 확인해야 합니다.
