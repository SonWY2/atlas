# 코드 변환(현대화) 프로세스 상세 시퀀스 다이어그램

이 문서는 프로젝트의 코드 변환 파이프라인을 메서드 호출 및 데이터 흐름 단위로 시각화한 **Ultra-Detailed Sequence Diagram**입니다.

## 1. 개요 (Overview)

전체 프로세스는 오케스트레이션 스크립트(`modernize_and_evaluate.py`)가 `atlas` CLI를 실행하며 시작되고, `atlas` 내부에서 `Coder`, `RepoMap`, `Model` 객체들이 상호작용하며 코드를 변환합니다.

## 2. 상세 시퀀스 다이어그램 (Detailed Sequence Diagram)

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

## 3. 단계별 상세 설명 (Step-by-Step Logic)

### 1. 실행 (Execute)
*   **Caller**: `evals/codebleu/modernize_and_evaluate.py`
*   **Action**: `subprocess.run`을 통해 `atlas` CLI를 별도 프로세스로 실행합니다.
*   **Arguments**: `--message "Convert..."`, `--yes-always`, `--no-cache-prompts`.

### 2. 초기화 (Init)
*   **Module**: `cli/main.py`
*   **Action**: `Coder.create()` 팩토리 메서드를 호출합니다.
*   **Logic**: 모델(`gpt-4o`)에 설정된 `edit_format="diff"`를 확인하고 `EditBlockCoder` 클래스를 인스턴스화합니다. 동시에 `RepoMap` 객체도 초기화됩니다.

### 3. 실행 루프 (Run)
*   **Method**: `Coder.run()` -> `Coder.run_one()`
*   **Logic**: 사용자 메시지를 처리하는 메인 루프입니다.

### 4. 컨텍스트 수집 (Context Gathering)
*   **RepoMap**:
    *   `get_ranked_tags_map()`: 전체 저장소 파일을 스캔합니다.
    *   **Tree-sitter**: 각 파일을 파싱하여 함수/클래스 정의와 참조를 추출합니다.
    *   **PageRank**: 추출된 참조 그래프를 기반으로 코드의 중요도를 계산합니다.
    *   **TreeContext**: 중요도가 높은 코드를 중심으로 요약된 맵(Map)을 생성합니다.
*   **Target File**: 변환할 COBOL 파일을 직접 읽어옵니다(`get_files_content`).

### 5. LLM 상호작용 (LLM Interaction)
*   **Method**: `Coder.send_message()`
*   **Payload**: 시스템 프롬프트 + RepoMap + 대상 파일 내용 + "Convert..." 메시지.
*   **Action**: `litellm` 라이브러리를 통해 OpenAI API(또는 설정된 모델)를 호출합니다.

### 6. 변경사항 적용 (Apply Edits)
*   **Parsing**: `EditBlockCoder.get_edits()`
    *   `find_original_update_blocks()`: 정규식(`<<<<<<< SEARCH`)을 사용하여 응답에서 변경 블록을 추출합니다.
*   **Applying**: `EditBlockCoder.apply_edits()`
    *   `do_replace()`: 원본 파일 내용과 `SEARCH` 블록을 매칭합니다.
    *   **Fallback**: 정확히 일치하지 않을 경우 `difflib`의 퍼지 매칭을 사용하여 가장 유사한 위치를 찾습니다.
    *   **File Write**: 수정된 내용을 디스크에 덮어씁니다.
