# HB Toolkit

Blender 5+ 리깅 툴킷(Extension). 사용 문서는 `guide/`에 있고 목차는 [guide/README.md](guide/README.md)입니다.

## 질문에 답하기 전에 읽을 문서

- Facial 탭 0. 설정(머리 본, 파츠 메쉬, 마커)과 1. 엣지 등록: [guide/facial-setup.md](guide/facial-setup.md)
  - 마커를 어떻게 놓는지, 왜 그렇게 만들었는지, 한계와 개선안, 리그 생성 전 체크리스트가 있습니다.
  - "마커 상태 확인해 줘" 같은 요청은 이 문서의 체크리스트와 "Claude로 이 단계를 확인하는 법"을 따릅니다.
- 설치·업데이트: [guide/installation-and-updates.md](guide/installation-and-updates.md)
- 저장소 구조·빌드·릴리즈: [README.md](README.md)

## 코드 위치 (Facial)

- `facial/template.py`: 마커 이름, 기준(rain) 위치, 마커와 본의 관계
- `facial/markers.py`: 마커 오브젝트(색, 모양, 선택 잠금)
- `facial/operators.py`: 패널 버튼 동작(마커 추가·미러·재배치, 엣지 등록, 리그 생성)
- `facial/ui.py`: Facial 탭 패널 배치

## 작업 규칙

- 커밋 메시지는 Conventional Commits(`type(scope): summary`, 요약은 영어).
- 버전은 `blender_manifest.toml`의 `version` 한 곳에서만 바꿉니다.
- 사용자의 .blend 파일을 크게 바꾸는 작업은 백업을 먼저 만들고, 가능하면 사본을 백그라운드 Blender(`blender -b 파일 --python 스크립트`)로 먼저 시험합니다.
