# RoadDetailBuilder: AI 협업 가이드

이 문서는 RoadDetailBuilder 프로젝트에서 AI(Gemini)와 협업하기 위한 가이드라인을 정의한다.

## 1. 기본 원칙

1. **README 준수:** 모든 코드 생성 및 수정 요청 시 `PROJECT_README.md`에 정의된 개요, 기능, 규칙을 최우선으로 준수해야 한다.
    
2. **환경:** 모든 코드는 **Rhino 8 (Python 3)** 환경에서 `Rhino.Geometry` (as `geo`) 및 `ghpythonlib.components` (as `ghcomp`)를 기반으로 작성되어야 한다.
    
3. **컨벤션:** `utils.py` 및 `PROJECT_README.md`에서 정의된 코드 컨벤션(네이밍, 타입 힌트, Google 스타일 Docstring, 한국어 주석)을 반드시 따라야 한다.
    

## 2. 코드 생성 요청 시 (Prompt)

- **"다음 기능을 [파일]에 추가해줘:"**
    
- **"RoadDetailBuilder 프로젝트의 [기능]을 위한 [함수/클래스]를 작성해줘."**
    

### AI 준수 사항

- **상수 사용:** `5`, `8` (Laneline 스펙)과 같은 매직 넘버를 직접 사용하지 말고, `constants.py`에 정의된 상수를 `import`하여 사용한다. (e.g., `from constants import LANE_PAINT_LENGTH, LANE_GAP_LENGTH`)
    
- **API 활용:** `geo.Curve.Offset`, `ghcomp.Shatter`, `geo.AreaMassProperties` 등 Rhino 및 GHPython 라이브러리의 기능을 적극 활용한다.
    
- **방어적 코딩:** 함수 인자로 `None`이나 빈 리스트가 전달될 경우를 항상 대비하여 `if not curves:`와 같은 가드 구문을 포함한다.
    
- **단일 파일:** 요청된 모든 코드는 단일 Python 파일(`*.py`)로 생성하며, 다른 파일(e.g., `.txt`)을 생성하지 않는다.
    

## 3. 코드 수정 요청 시 (Prompt)

- **"[파일]의 [함수]를 [요구사항]에 맞게 수정해줘."**
    
- **"현재 코드에서 [문제점]이 발생하는데, [요구사항]을 반영하여 수정해줘."**
    

### AI 준수 사항

- **기존 스타일 유지:** 수정 시, 기존 코드의 스타일, 네이밍, 주석 규칙을 철저히 유지한다.
    
- **변경점 명시:** 코드 수정 후, 어떤 부분이 어떻게 변경되었는지 간략히 요약한다. (필요시)
    

## 4. 예시 상수 파일 (`constants.py`)

AI는 아래와 같은 `constants.py` 파일이 존재한다고 가정하고 코드를 작성해야 한다.

```
# constants.py
import math

# --- Tolerances ---
TOL = 0.001
ROUNDING_PRECISION = 3
BIGNUM = 10000.0

# --- Road Specs ---
LANE_PAINT_LENGTH = 5.0  # 차선 도색 길이 (5m)
LANE_GAP_LENGTH = 8.0    # 차선 공백 길이 (8m)

# --- Layer Names ---
LAYER_PREFIX_ROAD = "Road"
LAYER_PREFIX_CENTERLINE = "Centerline"
LAYER_PREFIX_LANE = "Lane"

LAYER_SRC_CENTERLINE_PARENT = "{}::{}".format(LAYER_PREFIX_ROAD, LAYER_PREFIX_CENTERLINE)
LAYER_BAKE_CENTERLINE = "{}::{}::{}".format(LAYER_PREFIX_ROAD, LAYER_PREFIX_LANE, "Centerline")
LAYER_BAKE_LANELINE = "{}::{}::{}".format(LAYER_PREFIX_ROAD, LAYER_PREFIX_LANE, "Laneline")
LAYER_BAKE_EDGELINE = "{}::{}::{}".format(LAYER_PREFIX_ROAD, LAYER_PREFIX_LANE, "EdgeLine")
```