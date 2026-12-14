# junwo0.github.io

백엔드 개발자 JUNWOO KIM의 개인 포트폴리오 사이트입니다.

- 사이트: https://junwo0.github.io/
- 배포: GitHub Pages (`main` 브랜치 루트, 빌드 단계 없음)

## 구성

| 섹션 | 내용 |
|---|---|
| 히어로 | 이름·직무·한 줄 소개, GitHub 바로가기, 프로젝트 8개 인덱스 표 |
| 경력 흐름 | IT 인프라에서 백엔드 개발로 (이전 / 지금 / 즐기는 일) |
| 프로젝트 | AMS, WMS, MMS, 네트워크 장애 진단 도구, 웹 섯다 게임, netsetman-clone |
| 사이드 프로젝트 | 코인봇(변동성 돌파 모의매매), 개인 AI 비서 자동화 |
| 기술 스택 | 언어 / 백엔드 / 도메인 / 운영 |

## 파일 구조

```
.
├── index.html   # 단일 페이지 (마크업 + 페이지 전용 스타일)
├── 404.html     # 없는 주소로 들어왔을 때 보여 줄 안내 페이지
├── tokens.css   # 색상·글꼴·간격·그림자 등 디자인 토큰
├── base.css     # 리셋과 공통 요소 스타일
└── README.md
```

디자인 값(색, 글꼴, 간격)은 모두 `tokens.css`에서만 정의하고, `index.html`과 `404.html`은 이 토큰만 참조합니다.

## 로컬에서 보기

빌드 도구가 필요 없습니다. 정적 서버로 폴더를 열면 됩니다.

```bash
python -m http.server 8000
# http://localhost:8000 접속
```

## 배포

`main` 브랜치에 push하면 GitHub Pages가 자동으로 다시 배포합니다.
(Settings → Pages → Source: Deploy from a branch, `main` / `/ (root)`)

## 커밋 메시지 규칙

[Conventional Commits](https://www.conventionalcommits.org/ko/v1.0.0/) 형식을 따릅니다.

| 타입 | 쓰임 |
|---|---|
| `feat:` | 섹션·페이지·기능 추가 |
| `fix:` | 레이아웃·링크·스타일 오류 수정 |
| `docs:` | README 등 문서 |
| `style:` | 동작 변화 없는 서식 정리 |
| `refactor:` | 구조 개선 |

예: `feat: 프로젝트별 저장소 공개 여부 표기`, `fix: 모바일 레이아웃 수정`

## 변경 이력

| 날짜 | 내용 |
|---|---|
| 2026-10-08 | 저장소 생성, 첫 랜딩 페이지 배포, 포트폴리오 섹션 추가, 실제 프로젝트로 교체 |
| 2026-12-05 | Cobalt 테마로 전면 리디자인, 프로젝트 인덱스 히어로, 사이드 프로젝트 추가 |
| 2026-12-14 | 중복 CSS 정리, 저장소 공개 여부 표기, Open Graph 메타, 404 페이지, README 추가 |

## 공개 범위

AMS, WMS, MMS, 네트워크 장애 진단 도구는 사내 운영 시스템이라 저장소를 공개하지 않습니다.
사이트에는 민감 정보를 제거한 개요만 싣습니다.
