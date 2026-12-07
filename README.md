[Tetrion PC Finder.md](https://github.com/user-attachments/files/35998055/Tetrion.PC.Finder.md)
# Tetrion PC Finder

Tetrion PC Finder는 테트리스 퍼펙트 클리어(PC) 해법과 구축(Build) 확률을 계산하는 단일 HTML 애플리케이션입니다. 보드 상태, 홀드, 회전 규칙, Next 큐를 입력하면 가능한 PC 해법·성공 확률·실패 큐·구축 확률을 계산합니다.

현재 기본 사용 대상은 [`index.html`](./index.html)입니다. 파일 내부에 HTML, CSS, JavaScript 계산 엔진, Worker 실행 코드와 다국어 UI가 함께 들어 있어 별도 프레임워크 없이 실행할 수 있습니다.

## 주요 기능

- PC 해법 탐색
- 확률만 계산하는 확률 모드
- 구축 모드에서 색칠한 셋업의 구축 가능 확률 계산
- 고정 피스와 랜덤 순서 그룹을 섞은 Next 큐 지원
- 홀드 및 빈 홀드 시작 조건 지원
- Jstris / TETR.IO 회전 및 킥 규칙 지원
- 180도 회전 옵션
- 백투백 유지 확률 계산
- See 기반 최선 선택 확률 계산
- 셋업 파인더 및 셋업별 PC 확률 계산
- Web Worker 병렬 계산 및 메인 스레드 fallback
- 계산 중 진행률 표시와 중지 기능
- 결과 해법의 보드 표시, 해법 필터링, 후멘 복사
- 보드 변경 후 자동으로 다시 계산하는 실시간 계산 모드
- 큐를 수정했을 때도 실시간 계산 결과 자동 갱신
- PC 모드와 구축 모드 간 보드·큐 상태 분리

## 실행 방법

Worker와 `localStorage`를 안정적으로 사용하려면 `file://`로 직접 열기보다 로컬 HTTP 서버로 실행하는 것을 권장합니다.

```bash
cd /home/ubuntu/upload
python3 -m http.server 8765
```

브라우저에서 다음 주소를 엽니다.

```text
http://127.0.0.1:8765/index_zh_clean.html
```

일반 데스크톱 환경에서는 `index_zh_clean.html`을 원하는 웹 서버에 업로드한 뒤 접속해도 됩니다. 외부 라이브러리나 빌드 과정은 필요하지 않습니다.

## 기본 사용 순서

1. 보드 높이를 설정합니다.
2. 보드 편집기에서 이미 채워진 칸을 입력합니다.
3. 필요한 경우 색상 팔레트로 셋업 대상 칸을 색칠합니다.
4. Next 큐를 입력합니다.
5. PC 찾기 또는 구축 확률 모드를 선택합니다.
6. 홀드·스핀·180도·See 등의 옵션을 설정합니다.
7. 실행 버튼을 누릅니다.

실시간 계산을 켜면 보드 색칠을 끝낸 뒤와 큐를 수정한 뒤 자동으로 계산이 예약됩니다. 입력 중에는 짧은 지연 시간이 적용되어 타이핑할 때마다 계산이 반복되지 않습니다.

## Next 큐 문법

고정 피스는 피스 문자를 순서대로 입력합니다.

```text
IOTSZJLIOT
```

대괄호 안의 피스는 순서가 랜덤인 그룹으로 처리됩니다.

```text
[IOTSZJL]
```

고정 피스와 랜덤 그룹을 함께 사용할 수 있습니다.

```text
[IOTSZJL]IOT
```

경우의 수가 지나치게 커지면 입력 큐를 줄이거나 일부 그룹을 고정 피스로 바꾸는 것이 좋습니다. 홀드가 켜져 있는 경우 PC에 필요한 피스 수보다 한 피스 더 긴 큐가 필요할 수 있습니다.

## PC 찾기 모드

PC 찾기 모드는 현재 보드에서 퍼펙트 클리어가 가능한 해법을 탐색합니다.

- `확률만`: 해법 목록을 만들지 않고 큐별 성공 확률을 계산합니다.
- `해법만`: 물리 해법 목록을 계산합니다.
- `See`: 보이는 Next 범위에서 최선 선택을 허용해 성공 확률을 계산합니다.
- `백투백 유지 확률`: PC 이후에도 백투백이 유지되는 경우를 별도로 집계합니다.
- `실시간 계산`: 보드와 큐 입력 변경 후 PC 계산을 자동 실행합니다.

결과 해법은 한 번에 전부 무거운 DOM으로 만들지 않고, 결과 목록 UI에서 필요한 범위 중심으로 표시합니다.

## 구축 확률 모드

`구축 확률` 모드는 색칠된 셋업 보드를 Next 큐의 앞부분으로 만들 수 있는 확률을 계산합니다.

구축 모드에서는 보드의 대상 칸을 피스 색상으로 칠해야 합니다. 예를 들어 I 피스로 만들 셋업은 I 색상으로 네 칸을 칠합니다. 회색 칸은 이미 존재하는 일반 보드 칸으로 처리되고, 색칠된 칸은 특정 피스로 채워야 하는 목표 칸으로 처리됩니다.

결과에는 다음 정보가 포함됩니다.

- 구축 확률
- 구축 가능한 큐 수와 전체 큐 수
- 실제 구축 예시 순서
- 구축할 수 없는 큐 목록
- 조건부 스핀·라인 삭제 조건
- 여러 보드 또는 연속 셋업의 결과
- 백투백 유지 확률(옵션 사용 시)

구축 모드에서는 PC 찾기 결과 영역을 표시하지 않습니다. 구축 결과는 별도의 구축 결과 영역에 표시됩니다.

## 계산 구조

애플리케이션은 다음 구조로 동작합니다.

- 입력 파서: 고정 피스, 랜덤 그룹, 큐 가중치 처리
- 물리 엔진: 피스 배치, 회전, 킥, 줄 삭제, 홀드 상태 처리
- PC 검색기: 가능한 보드와 해법 집합 탐색
- 확률 평가기: 큐별 성공 여부와 가중치 합산
- 구축 검색기: 색칠된 목표 칸을 만족하는 셋업 전이 탐색
- Worker 풀: 큐 분할 및 병렬 계산
- 결과 병합기: Worker 결과, 해법, 확률, 실패 큐 병합

C/WASM 코어 관련 실험 및 호환 파일은 아래에 별도로 보관되어 있습니다. 기본 HTML 동작을 수정할 때는 JavaScript 엔진과 C/WASM API의 규칙이 서로 어긋나지 않는지 확인해야 합니다.

## 파일 구성

| 파일 | 설명 |
|---|---|
| `index_zh_clean.html` | 현재 기본 통합 애플리케이션. 중국어 UI를 기본으로 하며 한국어·영어를 함께 지원 |
| `TetrionPCfinder.html` | 원본 HTML 비교 대상 |
| `TetrionPCfindercores.html` | C/WASM 코어 연동 기준 HTML |
| `TetrionPCfinder_parallel_Ccore_only_safe9.html` | 병렬 C-core 실험 변형 |
| `tetrion_pc_core.c` | C 물리 탐색 코어 및 PC 관련 API |
| `pccoreglue.js` | C/WASM API와 JavaScript 사이의 Glue 코드 |
| `/home/ubuntu/pccoreglue_compatible.js` | 별도 보존된 호환 Glue |
| `/home/ubuntu/CORE_OPTIMIZATION_REPORT.md` | 이전 C 코어 최적화 및 테스트 보고서 |

## 개발·검증

HTML 안의 JavaScript를 추출해 Node.js 문법 검사를 실행할 수 있습니다.

```bash
python3 - <<'PY'
from html.parser import HTMLParser
from pathlib import Path

class Parser(HTMLParser):
    def __init__(self):
        super().__init__()
        self.inside = False
        self.parts = []

    def handle_starttag(self, tag, attrs):
        if tag == 'script':
            self.inside = True

    def handle_endtag(self, tag):
        if tag == 'script':
            self.inside = False

    def handle_data(self, data):
        if self.inside:
            self.parts.append(data)

src = Path('index_zh_clean.html').read_text(encoding='utf-8')
p = Parser()
p.feed(src)
Path('/tmp/tetrion_app.js').write_text(p.parts[1], encoding='utf-8')
PY
node --check /tmp/tetrion_app.js
```

기본 회귀 테스트 항목:

- 빈 보드의 PC 찾기
- 고정 큐 PC 찾기
- 랜덤 bag 큐 PC 찾기
- `확률만` 모드
- `해법만` 모드
- 홀드 켜기·끄기
- See 계산
- 구축 모드에서 색칠된 셋업 계산
- 실시간 보드 변경 후 재계산
- 실시간 큐 변경 후 재계산
- PC 결과를 만든 뒤 구축 모드로 전환했을 때 PC 결과 숨김
- Worker 실행 및 Worker를 사용할 수 없는 환경의 메인 스레드 fallback

## 최근 수정 사항

### 구축확률 실행 오류 수정

구축 확률 준비 함수에서 선언되지 않은 `ext` 변수를 사용해 다음 오류가 발생하던 문제를 수정했습니다.

```text
ReferenceError: ext is not defined
```

현재 구축 엔진은 랜덤 7-bag 확장 값을 사용하지 않으므로 `ext`를 `0`으로 명시 초기화했습니다.

### 실시간 큐 변경 반영

실시간 계산은 이전에 보드 색칠 변경만 감지하고 큐 입력 변경은 결과만 지우고 재계산하지 않았습니다. 큐의 `input` 이벤트에서도 실시간 계산을 예약하도록 수정했습니다.

### 구축 모드에서 PC 결과 숨김

PC 결과 섹션이 구축 화면 아래에 남아 보이지 않도록 다음 영역을 구축 모드에서 강제로 숨깁니다.

- PC 결과 영역
- PC 후멘 복사 영역
- PC 실패 큐 영역

## 알려진 제한

- 입력 큐의 경우의 수가 매우 크면 계산 시간이 급격히 증가합니다.
- See 분석은 보이는 피스 수와 보드 상태에 따라 메모리를 많이 사용할 수 있습니다.
- 너무 큰 검색은 안전을 위해 중단되거나 확률 전용 경로로 전환될 수 있습니다.
- 구축 모드에서는 색칠된 목표 칸이 필요합니다. 색칠된 칸이 없으면 구축 확률을 계산할 수 없습니다.
- 브라우저의 Worker·메모리 제한에 따라 병렬 Worker 수와 계산 시간이 달라집니다.
- C/WASM 실험 파일은 현재 기본 통합 HTML의 모든 경로에서 직접 사용되는 것은 아니므로 API 변경 시 Glue와 호출 인자를 함께 검증해야 합니다.

## 라이선스 및 출처

이 저장소의 라이선스와 원본 프로젝트의 사용 조건은 별도 라이선스 파일 또는 원본 저장소 정책을 따릅니다. 파일을 외부에 배포하기 전에 원본 프로젝트의 라이선스와 포함된 코드·규칙 테이블의 배포 조건을 확인하세요.
