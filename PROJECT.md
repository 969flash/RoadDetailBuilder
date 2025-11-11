# RoadDetailBuilder 프로젝트

## 1. 개요

- **프로젝트 명:** RoadDetailBuilder
    
- **목표:** Rhino 레이어의 도로 중심선(PolylineCurve)을 기반으로, 실제 렌더링 및 모델링에 사용될 상세한 도로 요소(중앙선, 차선, 가장자리 선)를 생성.
    
- **개발 환경:** Rhino 8, Grasshopper (Python 3 컴포넌트)
    
- **주요 라이브러리:** `Rhino.Geometry` (as `geo`), `ghpythonlib.components` (as `ghcomp`)
    

## 2. 핵심 기능

### 2.1. 그래스호퍼 컴포넌트 사양

본 프로젝트의 로직은 단일 Python 3 컴포넌트 내에서 실행됨.

- **Inputs:**
    
    - `Run` (bool): `True`일 때만 스크립트 실행.
        
    - `Bake` (bool): `True`일 때 결과물을 지정된 레이어에 Bake.
        
    - `lane_width` (float): 개별 차선의 폭 (e.g., 3.5m).
        
    - `line_width` (float): 도색되는 선의 폭 (e.g., 0.15m).
        
- **Outputs:**
    
    - `centerlines` (List
        
        $$geo.Surface$$
        
        ): 생성된 중앙선 서페이스.
        
    - `lanelines` (List
        
        $$geo.Surface$$
        
        ): 생성된 차선 서페이스.
        
    - `edgelines` (List
        
        $$geo.Surface$$
        
        ): 생성된 가장자리 선 서페이스.
        

### 2.2. 데이터 구조

#### 입력 레이어 (Source)

- Rhino 문서 내의 특정 레이어에서 도로 중심선을 가져옴.
    
- **구조:** `Road::Centerline::{TotalWidth}`
    
- **예시:**
    
    - `Road::Centerline::6` (총 폭 6m 도로의 중심선)
        
    - `Road::Centerline::12` (총 폭 12m 도로의 중심선)
        
    - `{TotalWidth}`는 도로의 총 폭을 의미하며, 차선 수를 계산하는 데 사용됨. (e.g., 12m / `lane_width` 3m = 4차선)
        

#### 출력 레이어 (Bake Targets)

- `Bake` 입력이 `True`일 때, 생성된 서페이스가 아래 레이어에 Bake됨 (없을 시 자동 생성).
    
- `Road::Lane::Centerline`
    
- `Road::Lane::Laneline`
    
- `Road::Lane::EdgeLine`
    

## 3. 생성 요소 상세

- **공통:** 모든 '선(line)' 요소는 `line_width`를 폭으로 갖는 `Rhino.Geometry.Surface` 객체로 생성.
    
- **Centerline (중앙선):**
    
    - **2차선 도로:** 1줄의 실선 (Surface).
        
    - **3차선 이상 도로:** 2줄의 실선 (Surface). (중앙선 간격은 `line_width`와 동일하게 적용)
        
- **Laneline (차선):**
    
    - 차선과 차선 사이를 구분하는 점선 (Surface 리스트).
        
    - **도색 길이:** 5m
        
    - **공백 길이:** 8m
        
    - _참고: 이 값들은 `constants.py` 파일에 상수로 정의._
        
- **EdgeLine (가장자리 선):**
    
    - 도로의 가장자리 경계에서 `line_width * 2` 만큼 안쪽으로 오프셋된 위치에 생성되는 1줄의 실선 (Surface).
        

## 4. 코드 컨벤션 및 규칙 (Based on utils.py)

### 4.1. Naming (네이밍)

- **Functions & Variables:** `snake_case` (e.g., `get_road_width`, `centerline_curve`).
    
- **Classes:** `PascalCase` (e.g., `RoadProcessor`, `LineFactory`).
    
- **Constants:** `UPPER_SNAKE_CASE` (e.g., `TOLERANCE`, `LANE_PAINT_LENGTH`). 상수는 `constants.py` 파일에 모아서 관리.
    
- **Internal Methods/Classes:** `_leading_underscore` (e.g., `_create_offset`).
    
- **Rhino Aliases:** `import Rhino.Geometry as geo`, `import ghpythonlib.components as ghcomp`.
    

### 4.2. Typing (타입 힌트)

- `typing` 모듈을 사용한 **엄격한 타입 힌트**를 적용.
    
- `List`, `Tuple`, `Optional`, `Union` 등을 명확하게 표기.
    
- 복잡한 타입은 별도 별칭(Alias)으로 정의 (e.g., `CurveLike = Union[geo.Curve, List[geo.Curve]]`).
    

### 4.3. Docstrings (문서 문자열)

- **Google Style**을 준수.
    
- 모든 함수와 클래스, 메서드에 상세한 Docstring 작성 (한국어).
    
- `"""`로 시작하며, 첫 줄에 기능 요약.
    
- `Args:`, `Returns:`, `Raises:` 섹션을 포함.
    
    ```
    """커브를 주어진 벡터만큼 이동시킨 복사본을 반환합니다.
    
    Args:
        curve (geo.Curve): 이동할 원본 커브.
        vector (geo.Vector3d): 이동 벡터.
    
    Returns:
        geo.Curve: 이동된 커브의 복사본.
    """
    ```
    

### 4.4. Comments (주석)

- 코드 내 상세 설명은 `#` 를 사용하여 한국어로 작성.
    
- 파일 상단에 `_# -*- coding: utf-8 -*-_` 인코딩 명시.
    
- 논리적 코드 블록을 구분하기 위해 장식 주석 사용.
    
    ```
    # ==============================================================================
    # 1. 도로 중심선 처리 (Process Centerlines)
    # ==============================================================================
    ```
    

### 4.5. Imports (모듈 임포트)

1. Python 표준 라이브러리 (e.g., `math`, `functools`)
    
2. 서드파티 라이브러리 (e.g., `Rhino`, `ghpythonlib`)
    
3. 프로젝트 내부 모듈 (e.g., `from constants.py ...`, `from utils.py ...`)
    

### 4.6. Error Handling (오류 처리)

- 함수 시작 부분에서 `None` 또는 빈 리스트(`[]`) 입력을 항상 체크.
    
- `Rhino.Geometry` API 호출 등 실패 가능한 작업은 `try...except`로 감싸고, 실패 시 `None` 반환 또는 적절한 예외 발생.