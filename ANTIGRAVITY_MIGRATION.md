# Antigravity → Claude Code 마이그레이션 인수인계 문서 (`pup`)

> 작성일: 2026-12-08  
> 이 문서는 Antigravity 에이전트가 `C:\dev\mu\pup` (Mu Editor Windows MSI 패키저) 저장소에서 수행한 작업 이력과 컨텍스트를 Claude Code가 이어받아 작업할 수 있도록 정리한 인수인계 문서입니다.

---

## 1. 프로젝트 개요 & 기술 스택
- **프로젝트**: **pup** 포크 — `C:\dev\mu\mu64`를 Windows MSI 인스톨러로 패키징하는 Python/WiX 도구
- **로컬 경로**: `C:\dev\mu\pup`
- **연관 저장소**: `C:\dev\mu\mu64` (`make win64` 시 이 로컬 `pup`을 사용)
- **기술 스택**: Python, WiX Toolset (`.wxs` 템플릿), `pkginfo`

---

## 2. 빌드·사용 방법 (Windows / PowerShell)
- `C:\dev\mu\pup` 수정 후 커밋하고, `C:\dev\mu\mu64`의 Conda `py310` 환경에서 editable 설치 또는 `make win64`로 MSI를 빌드하여 검증합니다.

---

## 3. Antigravity 수행 작업 이력

### 2026-11-05 ~ 11-06 (대화 `fed21274`, 커밋 `8843302` ~ `226b3cc`)
1. **구버전 제거 확인 다이얼로그 추가 (`8843302`)**:
   - 새 버전 MSI 설치 시 기존 버전이 설치되어 있으면 사용자에게 제거 여부를 확인하고 정리하는 WiX UI 흐름 추가.
2. **MSI 업그레이드 시 구형 venv 정리 (`03b8de6`)**:
   - `%LOCALAPPDATA%\python\mu\`에 방치되던 이전 버전 venv 및 `.FAILED`/`.SUPERSEDED` 폴더가 업그레이드 시 함께 정리되도록 개선.
3. **동일 버전 재설치/업그레이드 감지 수정 (`62c1956`)**:
   - WiX `MajorUpgrade` / 버전 비교에 `IncludeMaximum=yes` 설정하여 동일 버전 재설치 시 Windows '설치된 앱'에 Mu가 2개 중복 등록되던 문제 해결.
4. **Metadata 2.3+ 지원 및 저작자 fallback (`9a8e64b`, `226b3cc`)**:
   - 최신 Python 패키징 메타데이터(2.3+)를 `pkginfo`가 파싱하지 못해 앱 저작자 정보가 비던 문제 수정 및 저작자 fallback을 `RoboticsWare`로 지정.

---

## 4. 주요 설계 결정·주의사항
- `pup`의 WiX 템플릿(`.wxs`) 변경 사항은 커밋 및 `mu64` 빌드 환경에 재설치/반영되어야 `make win64` 결과물에 적용됩니다.
- 앱 저작자 표기는 원저자 & `RoboticsWare`가 유지되어야 합니다.

---

## 5. 미완료 작업 / 다음 할 일
- 현재 작업 트리 깨끗함 (`226b3cc`). `mu64` 신규 버전 MSI 배포 시 업그레이드 시나리오(동일 버전 재설치 / 구버전 업그레이드 / venv 정리) 실기기 검증 권장.

---

## 6. 사용자 선호 및 작업 규칙
- **즉시 적용 / 최소 변경 원칙 / 근본적 해결**: WiX/패키징 버그도 임시 수동 삭제가 아닌 인스톨러 레벨의 근본 해결을 선호.
