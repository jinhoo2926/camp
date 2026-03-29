# 스크린 리더 by. Evolve Ver.1

시각 장애인과 저시력 사용자를 위한 접근성 앱 MVP입니다. 현재 범위는 Windows 11 데스크톱과 Android 14+이며, Apple 플랫폼은 고려 대상에서 제외합니다.

## 리포지토리 분석 요약

- 기존 프로젝트 파일이 없는 빈 리포지토리였습니다.
- 기존 기술 스택이 없어서 요청하신 권장 방향을 기준으로 새 구조를 만들었습니다.
- Phase 1은 `Python 3.12 + PySide6 + Windows UI Automation + OpenCV + TTS 추상화`로 설계했습니다.
- Phase 2는 `Kotlin + Jetpack Compose + AccessibilityService + CameraX + Android TTS` 방향으로 Android 기본 UI, 상태 관리, 접근성 서비스 연결 구조를 추가했습니다.

## 구현 계획

1. 공통 shared 레이어를 먼저 만들고 모드, 권한, 안내, 분석 인터페이스를 분리합니다.
2. Windows 11 데스크톱 MVP를 홈/설정 중심의 단순한 UI로 구현합니다.
3. 화면 읽기 모드, F+J 모드 전환, 카메라 분석, 튜토리얼, 마지막 안내 재생을 연결합니다.
4. mock analyzer와 synthetic fixture, pytest 테스트를 추가합니다.
5. Android 홈/설정 UI, 접근성 서비스, TTS, 권한 안내 흐름을 안정화합니다.
6. README에 지원 범위, 한계, 안전 주의사항을 명확히 남깁니다.

## 폴더 구조

- `desktop_windows/`: Windows 11 우선 MVP 앱
- `desktop_windows/src/evolve_access/shared/`: 공통 로직
- `desktop_windows/src/evolve_access/platform/windows/`: Windows 전용 구현
- `desktop_windows/tests/`: pytest 테스트
- `fixtures/`: mock 데모용 metadata와 synthetic frame
- `android_app/`: Android 앱 구조, 접근성 서비스, 홈/설정 UI

## Phase 1: Windows 11 MVP

### 포함된 기능

- 홈 화면과 설정 화면 중심의 단순한 PySide6 UI
- 시작 시 권한 상태 점검
- 권한 부족 시 이유를 짧은 문장으로 안내
- 화면 읽기 모드에서 포커스 요소와 마우스 위치의 UI Automation 요소 읽기
- 읽기 길이 2단계: 짧게 읽기 / 자세히 읽기
- 최근 1~3개 안내 다시 읽기
- 음성 속도, 음량, 일시정지/재생
- 첫 실행 튜토리얼 자동 재생
- 앱 포커스 상태에서 `F + J` 동시 입력으로 모드 전환
- 카메라 모드에서 OCR, 신호등 색상, 기본 장애물/위험 요약
- 카메라가 없으면 fixture 기반 mock 프레임으로 데모 실행

### 설치 방법

1. Python 3.12를 설치합니다.
2. Tesseract OCR을 사용하려면 별도로 설치하고 PATH에 추가합니다.
3. Gemini 클라우드 분석을 함께 쓰려면 `GEMINI_API_KEY` 환경변수를 준비합니다.
4. 아래 명령으로 Windows 앱 의존성을 설치합니다.

```powershell
cd desktop_windows
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -e .[dev,ocr,gemini]
```

### 실행 방법

```powershell
cd desktop_windows
.venv\Scripts\Activate.ps1
python -m evolve_access.app.main
```

또는

```powershell
cd desktop_windows
.venv\Scripts\Activate.ps1
evolve-access
```

### 테스트 실행 방법

```powershell
cd desktop_windows
.venv\Scripts\Activate.ps1
pytest
```

### 선택형 Gemini 분석

- 기본값은 `OFF`입니다.
- Windows에서는 아래 환경변수를 설정하면 Gemini 기반 장면 보강 분석을 함께 사용합니다.

```powershell
$env:GEMINI_API_KEY="YOUR_KEY"
$env:EVOLVE_ENABLE_GEMINI="1"
$env:EVOLVE_GEMINI_MODEL="gemini-2.5-flash"
```

- Android에서는 [local.properties.example](/C:/Users/user/Desktop/%EC%8A%A4%ED%81%AC%EB%A6%B0%20%EB%A6%AC%EB%8D%94%20by.%20Evolve%20Ver.1/android_app/local.properties.example)를 참고해 `android_app/local.properties`에 값을 넣습니다.
- Gemini 분석은 네트워크 전송이 발생하므로 개인정보 보호 기본값을 해치지 않도록 명시적으로 켰을 때만 동작합니다.

### 플랫폼별 권한 설정 방법

#### Windows 11

- 카메라:
  `설정 > 개인정보 및 보안 > 카메라`에서 데스크톱 앱 카메라 접근을 켭니다.
- 화면 읽기 접근:
  Windows에는 Android처럼 별도의 접근성 권한 토글이 있는 구조가 아닙니다.
  다만 대상 앱이 관리자 권한으로 실행 중이면 현재 앱도 같은 권한 수준이어야 UI Automation이 읽히는 경우가 있습니다.
- 음성 출력:
  기본 스피커 또는 이어폰 출력이 활성화되어 있어야 합니다.

앱은 권한을 자동 승인하지 않습니다. 부족하거나 제한된 상태를 감지하면 이유를 읽어 주고 설정 화면으로 유도합니다.

### 현재 지원 범위

- Windows 11 우선
- Android 14+ 구조 포함
- Android 홈/설정 Compose UI 포함
- Android AccessibilityService 기반 화면 읽기 이벤트 읽기 포함
- Android TTS, 마지막 안내 다시 읽기, 튜토리얼, 햅틱 설정 포함
- Android CameraX 프리뷰와 기본 카메라 분석 연결 포함
- Android 카메라 모드에서 밝기, 장애물 가능성, 신호등 색상에 대한 보수적 휴리스틱 안내 포함
- Windows와 Android 모두 선택형 Gemini 기반 장면 보강 분석 지원
- macOS, iOS, iPadOS는 현재 범위에 포함하지 않음
- 라이브 카메라가 있으면 OpenCV 기반 실시간 분석
- 카메라가 없으면 `fixtures/frames/` 기반 mock 데모
- OCR은 `pytesseract`가 설치된 경우 동작
- 신호등 색상은 간단한 HSV 기반 분석
- 장애물은 윤곽 기반의 근사 추정
- 사람 인식은 OpenCV HOG 기반 count/position 위주

### 알려진 한계

- 현재 `F + J`는 앱 포커스 상태에서 안정적으로 동작하도록 구현되어 있습니다.
  전역 글로벌 핫키 수준으로 모든 앱 위에서 동작하는 구현은 아직 넣지 않았습니다.
- Windows 화면 읽기는 대상 앱이 UI Automation 정보를 노출할 때만 잘 동작합니다.
- OCR 정확도는 Tesseract 설치와 카메라 화질, 조명에 크게 영향을 받습니다.
- 신호등 분석은 단순 색상 기반이라 복잡한 야외 환경에서 오탐이 날 수 있습니다.
- 횡단보도 통행 가능 여부는 “참고용 추정”만 제공합니다.
- 사람의 옷차림, 자세, 표정은 현재 Windows live mode에서 안정적으로 추론하지 않습니다.
  이 정보는 mock fixture 데모 흐름과 추후 모델 교체 포인트로만 준비했습니다.
- 음성 일시정지/재생은 pyttsx3 제약 때문에 완전한 이어듣기가 아니라 마지막 안내 재생 위주입니다.
- Android 카메라 분석은 기본 휴리스틱 기반이라 OCR, 사람 속성 설명, 횡단보도 판단은 아직 제한적입니다.
- Android 카메라 분석도 참고용 추정이며 실제 이동 판단을 대체하지 않습니다.
- Gemini를 켜면 정확도가 좋아질 수 있지만, 네트워크 지연과 비용, 외부 전송에 따른 개인정보 고려가 필요합니다.

### 안전 관련 주의사항

- 이 앱의 카메라 상황 인식은 안전 보조용 참고 정보입니다.
- “건너가도 안전합니다”처럼 단정하지 않고 항상 보수적으로 말하도록 설계했습니다.
- 실제 이동, 횡단, 회피 판단은 사용자가 주변 소리와 물리적 환경을 다시 확인한 뒤 결정해야 합니다.

### 단축키

- `F + J`: 앱 포커스 상태에서 화면 읽기 모드와 카메라 모드 전환

## 테스트 대상

- `ModeManager`
- `PermissionManager`
- `AnnouncementManager` debounce/throttle
- OCR 결과 정규화
- `TrafficLightAnalyzer`
- mock scene analyzer flow

## 현재 실행/테스트 결과

- 코드 구조와 테스트 파일은 생성했습니다.
- 현재 작업 환경에는 `python`, `py`, `java`가 설치되어 있지 않아 실제 실행과 pytest 실행은 완료하지 못했습니다.
- 따라서 이 저장소의 현 상태는 “구현 완료 + 로컬 런타임 부재로 미실행” 상태입니다.

## 남은 확장 포인트

- Windows 전역 글로벌 핫키와 더 안정적인 UI Automation hover 추적
- ONNX 또는 MediaPipe 계열 모델을 연결한 사람/장면 인식 고도화
- 교차로, 접근 물체, 카운트다운 숫자에 대한 더 정밀한 analyzer 교체
- 이어폰/오디오 채널 정책 분리
- Android OCR과 더 정밀한 신호등/카운트다운 판독 연결
- Android 사람/장면 인식 모델 고도화
