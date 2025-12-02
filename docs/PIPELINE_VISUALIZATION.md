# 코드 변환(현대화) 파이프라인 심층 분석 (Deep Dive)

이 문서는 프로젝트 내에서 COBOL 코드를 Python으로 변환(현대화)하는 파이프라인의 기술적 세부 사항을 다룹니다. 스크립트 실행부터 내부 알고리즘까지의 상세 흐름을 분석합니다.

## 1. 오케스트레이션 파이프라인 (Orchestration Pipeline)

현대화 작업의 최상위 제어는 `evals/codebleu/modernize_and_evaluate.py` 스크립트가 담당합니다.

### 워크플로우 (Workflow)
1.  **초기화 (Initialization)**:
    *   `CodeBLEUEvaluator` 초기화 (CodeBLEU 계산기).
    *   `find_cobol_files`: `data_dir`를 재귀적으로 탐색하여 `*.cbl` 파일을 식별.
2.  **처리 루프 (Processing Loop)**:
    *   각 COBOL 파일에 대해 `atlas` CLI를 서브프로세스(`subprocess.run`)로 실행.
    *   **핵심 설정**:
        *   `--message "Convert ..."`: 싱글 에이전트 모드 강제.
        *   `--yes-always`: 비대화형 모드.
        *   `--no-cache-prompts`: 컨텍스트 오염 방지.
        *   `--map-refresh manual`: 속도 최적화 (불필요한 RepoMap 재생성 방지).
3.  **평가 (Evaluation)**:
    *   생성된 Python 파일과 정답지(Groundtruth)를 비교하여 CodeBLEU 점수(N-gram, Syntax, Dataflow) 산출.

---

## 2. Atlas 내부 파이프라인 심층 분석 (Internal Pipeline Deep Dive)

`atlas` CLI가 실행되면 내부적으로 다음 6단계의 파이프라인을 거쳐 코드가 변환됩니다.

### [Phase 1] 초기화 및 코더 선택 (Initialization & Coder Selection)
*   **담당 모듈**: `cli/main.py`, `src/coders/base_coder.py`, `src/core/models.py`
*   **로직**:
    1.  사용자가 지정한 모델(`gpt-4o` 등)의 메타데이터를 `src/resources/model-settings.yml`에서 로드합니다.
    2.  모델의 `edit_format` 속성을 확인합니다. (`gpt-4o`의 경우 `diff` 포맷).
    3.  `Coder.create()` 팩토리 메서드가 `edit_format="diff"`에 매핑되는 **`EditBlockCoder`** 클래스를 인스턴스화합니다.

### [Phase 2] 컨텍스트 수집 (Context Gathering)
*   **담당 모듈**: `src/git/repomap.py`, `src/coders/base_coder.py`
*   **상세 기술 (Deep Tech)**:
    *   **RepoMap (저장소 지도)**:
        *   **파싱 (Parsing)**: `Tree-sitter` 라이브러리를 사용하여 소스 코드를 AST(Abstract Syntax Tree)로 파싱하고, `*.scm` 쿼리 파일을 통해 정의(Definition)와 참조(Reference) 태그를 추출합니다.
        *   **그래프 구성**: 추출된 태그를 노드(Node)로, 참조 관계를 엣지(Edge)로 하는 그래프를 `NetworkX`로 구성합니다.
        *   **랭킹 (Ranking)**: `PageRank` 알고리즘을 사용하여 코드의 중요도를 계산합니다. 채팅에 언급된 식별자는 가중치(Personalization)를 부여받아 상위에 랭크됩니다.
        *   **최적화**: LLM의 컨텍스트 윈도우(Token Limit)를 초과하지 않도록 중요도 순으로 트리 구조를 요약(Pruning)합니다.
    *   **직접 파일 읽기**: 변환 대상 파일(COBOL)은 전체 내용을 읽어 프롬프트에 포함합니다.

### [Phase 3] 프롬프트 엔지니어링 (Prompt Engineering)
*   **담당 모듈**: `src/coders/base_coder.py`, `src/coders/editblock_prompts.py`
*   **구조 (Structure)**:
    1.  **시스템 프롬프트 (System Prompt)**: "Act as an expert software engineer..." 등의 페르소나 정의 및 `SEARCH/REPLACE` 블록 사용 규칙 명시.
    2.  **파일 컨텐츠 (File Content)**:
        *   `RepoMap`: 요약된 저장소 구조.
        *   `Files`: 펜스(` ``` `)로 감싸진 전체 파일 내용.
    3.  **사용자 메시지 (User Message)**: "Convert this COBOL file to Python..."

### [Phase 4] LLM 상호작용 (LLM Interaction)
*   **담당 모듈**: `src/core/models.py`, `src/core/llm.py` (`litellm` wrapper)
*   **동작**:
    *   구성된 메시지 리스트를 `litellm.completion()`을 통해 API로 전송합니다.
    *   `temperature`, `stream` 등의 파라미터가 모델 설정에 따라 적용됩니다.

### [Phase 5] 응답 파싱 (Response Parsing)
*   **담당 모듈**: `src/coders/editblock_coder.py` (`find_original_update_blocks`)
*   **알고리즘**:
    *   LLM의 응답 스트림에서 정규식(Regex)을 사용하여 변경 블록을 실시간으로 감지합니다.
    *   **블록 포맷**:
        ```
        <<<<<<< SEARCH
        (변경할 원본 코드)
        =======
        (변경된 새 코드)
        >>>>>>> REPLACE
        ```
    *   **파일명 추론 (`find_filename`)**: 블록 바로 윗줄이나 이전 3줄 이내에서 파일명을 찾습니다. 정확한 파일명이 없으면 퍼지 매칭(Fuzzy Matching, `difflib.get_close_matches`)이나 확장자 기반 추론을 수행합니다.

### [Phase 6] 변경사항 적용 (Edit Application)
*   **담당 모듈**: `src/coders/editblock_coder.py` (`apply_edits`, `do_replace`)
*   **적용 전략 (Application Strategies)**:
    1.  **완전 일치 (Exact Match)**: `SEARCH` 블록의 내용이 파일 내에 정확히 존재하면 교체합니다.
    2.  **공백 유연성 (Whitespace Flexible)**: LLM이 들여쓰기(Indentation)를 실수한 경우, 상대적인 들여쓰기 패턴을 분석하여 매칭을 시도합니다 (`replace_part_with_missing_leading_whitespace`).
    3.  **Ellipsis 처리 (`try_dotdotdots`)**: LLM이 코드를 생략하여 `...`으로 표기한 경우, 해당 부분을 건너뛰고 매칭합니다.
    4.  **퍼지 매칭 (Fuzzy Match)**: 위 방법들이 실패할 경우 `difflib.SequenceMatcher`를 사용하여 유사도 0.8 이상인 가장 비슷한 코드 블록을 찾아 교체합니다 (`replace_closest_edit_distance`).

---

## 3. 요약 (Summary)

이 프로젝트는 **싱글 에이전트(EditBlockCoder)** 파이프라인을 사용하여 효율적이고 결정적인 코드 변환을 수행합니다. 특히 **RepoMap**을 통한 지능적인 컨텍스트 관리와 **EditBlockCoder**의 강력한 파싱/적용 로직이 결합되어, 단순한 LLM 호출 이상의 정교한 코드 수정 기능을 제공합니다.
