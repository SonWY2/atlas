# 코드 변환(현대화) 파이프라인 심층 분석 (Deep Dive)

이 문서는 프로젝트 내에서 COBOL 코드를 Python으로 변환(현대화)하는 파이프라인의 기술적 세부 사항을 다룹니다. 오케스트레이션 스크립트 실행부터 Atlas 내부의 알고리즘 동작까지의 상세 흐름을 **시퀀스 다이어그램**과 **단계별 기술 분석**으로 설명합니다.

## 1. 상세 시퀀스 다이어그램 (Sequence Diagram)

다음은 `modernize_and_evaluate.py` 스크립트 실행부터 파일 시스템 변경까지의 호출 흐름을 시각화한 것입니다.

```ascii
[Orchestrator]      [Atlas CLI]       [Coder]       [RepoMap]       [Model/LLM]      [FileSystem]
(modernize.py)      (main.py)      (EditBlock)    (repomap.py)      (models.py)      (Disk)
      |                  |               |              |                |                |
      |=== 1. EXECUTE ===|               |              |                |                |
      | run(["atlas"...])|               |              |                |                |
      |----------------->|               |              |                |                |
      |                  |=== 2. INIT ===|              |                |                |
      |                  | Coder.create()|              |                |                |
      |                  |-------------->|              |                |                |
      |                  |               | __init__()   |                |                |
      |                  |               |------------->|                |                |
      |                  |               |              |                |                |
      |                  |=== 3. RUN === |              |                |                |
      |                  | coder.run()   |              |                |                |
      |                  |-------------->|              |                |                |
      |                  |               |=== 4. CONTEXT GATHERING ===   |                |
      |                  |               | run_one()    |                |                |
      |                  |               | -> format_messages()          |                |
      |                  |               |    -> get_repo_map()          |                |
      |                  |               |              | get_ranked_tags_map()           |
      |                  |               |              |--------------->| scan files...  |
      |                  |               |              |                |--------------->|
      |                  |               |              |                |<-- content ----|
      |                  |               |              | [Parse: Tree-sitter]            |
      |                  |               |              | [Rank: PageRank]                |
      |                  |               |              | [Build: TreeContext]            |
      |                  |               |<-- map_str --|                |                |
      |                  |               |              |                |                |
      |                  |               | -> get_files_content()        |                |
      |                  |               |------------------------------>| read target    |
      |                  |               |                               |--------------->|
      |                  |               |                               |<-- content ----|
      |                  |               |                               |                |
      |                  |               |=== 5. LLM INTERACTION ===     |                |
      |                  |               | send_message()                |                |
      |                  |               | -> model.send_completion()    |                |
      |                  |               |------------------------------>|                |
      |                  |               |                               | litellm.completion()
      |                  |               |                               |---------------> (Remote API)
      |                  |               |                               |<-- JSON ------- (Response)
      |                  |               |<-- completion object ---------|                |
      |                  |               |                               |                |
      |                  |               |=== 6. APPLY EDITS ===         |                |
      |                  |               | apply_updates()               |                |
      |                  |               | -> get_edits()                |                |
      |                  |               |    [Regex: find_original_update_blocks]        |
      |                  |               |    (<<<<<<< SEARCH ... >>>>>>> REPLACE)        |
      |                  |               |                               |                |
      |                  |               | -> apply_edits()              |                |
      |                  |               |    -> do_replace()            |                |
      |                  |               |       [Fuzzy Match: difflib]  |                |
      |                  |               |       [Exact Match]           |                |
      |                  |               |                               | write_text()   |
      |                  |               |------------------------------>|--------------->|
      |                  |               |                               |<-- ok ---------|
      |                  |               |                               |                |
      |                  |<-- return ----|              |                |                |
      |<-- exit code ----|               |              |                |                |
      |                  |               |              |                |                |
```

## 2. 단계별 상세 기술 분석 (Detailed Technical Analysis)

### [Phase 1] 초기화 및 코더 선택 (Initialization)
*   **담당 모듈**: `cli/main.py`, `src/coders/base_coder.py`
*   **로직**:
    1.  사용자가 지정한 모델(`gpt-4o` 등)의 설정을 로드합니다.
    2.  `edit_format="diff"` 설정을 확인하고 **`EditBlockCoder`**를 선택합니다.
    3.  이 단계에서 `RepoMap` 객체가 생성되며, 캐시된 태그 데이터가 있으면 로드합니다.

### [Phase 2] 컨텍스트 수집 (Context Gathering)
*   **담당 모듈**: `src/git/repomap.py`
*   **기술 스택**: **Tree-sitter** (파싱), **NetworkX** (그래프), **PageRank** (랭킹).
*   **동작 원리**:
    1.  **태그 추출**: Tree-sitter를 사용해 모든 소스 코드의 정의(Definition)와 참조(Reference)를 식별합니다.
    2.  **그래프 구성**: 파일 간의 의존성 그래프를 메모리에 구성합니다.
    3.  **랭킹**: PageRank 알고리즘으로 각 심볼의 중요도를 계산합니다. 채팅 맥락에 관련된 파일은 가중치를 더 받습니다.
    4.  **TreeContext 생성**: 중요도가 높은 코드를 중심으로, 함수 본문(Body)을 생략하고 시그니처만 남긴 '요약 맵'을 생성합니다.

### [Phase 3] 프롬프트 구성 (Prompt Construction)
*   **담당 모듈**: `src/coders/base_coder.py`
*   **구성 요소**:
    *   **시스템 프롬프트**: 페르소나 및 포맷 지침.
    *   **Repo Map**: Phase 2에서 생성된 저장소 요약.
    *   **파일 컨텐츠**: 변환 대상 COBOL 파일의 전체 내용(Read-only 모드가 아님).
    *   **사용자 요청**: "Convert this COBOL file to Python..."

### [Phase 4] LLM 상호작용 (LLM Interaction)
*   **담당 모듈**: `src/core/llm.py`
*   **방식**: `litellm` 라이브러리를 래퍼로 사용하여 OpenAI API와 통신합니다. `stream=True`가 기본값이지만, 스크립트 실행 시 `--no-stream`으로 비활성화되어 일괄 응답을 받습니다.

### [Phase 5] 응답 파싱 (Response Parsing)
*   **담당 모듈**: `src/coders/editblock_coder.py`
*   **알고리즘**:
    *   **Regex**: `<<<<<<< SEARCH`와 `>>>>>>> REPLACE` 패턴을 사용하여 변경 블록을 추출합니다.
    *   **파일명 추론**: 블록 주변의 텍스트를 분석하여 대상 파일을 식별합니다.

### [Phase 6] 변경사항 적용 (Edit Application)
*   **담당 모듈**: `src/coders/editblock_coder.py`
*   **전략**:
    1.  **Exact Match**: 원본 코드가 정확히 일치하면 교체합니다.
    2.  **Fuzzy Match**: LLM이 공백이나 사소한 문자를 틀렸을 경우, `difflib.SequenceMatcher` (유사도 0.8 이상)를 사용하여 가장 비슷한 위치를 찾아 적용합니다.

---

## 3. 부록: Repo Map 시뮬레이션 (Repo Map Simulation Sample)

`RepoMap`이 `TreeContext`를 사용하여 코드를 어떻게 요약하는지 보여주는 시뮬레이션 예시입니다. 함수나 클래스의 **선언부(Signature)**는 유지하되, **구현부(Body)**는 생략하거나 요약하여 토큰을 절약합니다.

### 원본 코드 (Original Python File: `calculator.py`)
```python
class Calculator:
    """간단한 계산기 클래스입니다."""

    def __init__(self, initial_value=0):
        self.value = initial_value
        self.history = []

    def add(self, x):
        """값을 더합니다."""
        self.value += x
        self.history.append(f"Add {x}")
        return self.value

    def subtract(self, x):
        """값을 뺍니다."""
        self.value -= x
        self.history.append(f"Sub {x}")
        return self.value

def helper_function():
    print("이 함수는 보조 기능을 수행합니다.")
    # 긴 로직...
```

### 생성된 Repo Map (Generated Map)
`TreeContext`가 중요도가 높은 심볼(클래스, 메서드 정의)을 중심으로 요약한 형태입니다.

```python
calculator.py:
⋮...
class Calculator:
    """간단한 계산기 클래스입니다."""

    def __init__(self, initial_value=0):
⋮...
    def add(self, x):
        """값을 더합니다."""
⋮...
    def subtract(self, x):
        """값을 뺍니다."""
⋮...
def helper_function():
⋮...
```
*참고: `⋮...` 표시는 생략된 코드 블록을 나타냅니다.*
