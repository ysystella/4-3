# AI 기반 소셜 미디어 콘텐츠 자동 생성 시스템

하나의 주제를 입력하면 Claude Sonnet 4가 공통 기획안을 만들고, GPT-5.4가 블로그·인스타그램·X 콘텐츠를 생성한다. GPT Image 2로 대표 이미지를 만든 뒤 결과를 Notion에 저장하는 Make 기반 자동화 프로젝트다.

## 프로젝트 링크

- **Notion 협업 페이지:** https://app.notion.com/p/AI-433a5453307e808a9afccf908446ffa6?source=copy_link
- **Make 시나리오:** https://us2.make.com/public/shared-scenario/JomaX3JFj7q/new-scenario


## 사용 도구

- Make — 입력 트리거, HTTP API 연동, JSON 파싱 및 저장 자동화
- Claude Sonnet 4 — 공통 콘텐츠 기획
- GPT-5.4 — 플랫폼별 텍스트 생성
- GPT Image 2 — 대표 이미지 생성
- Notion — 콘텐츠 및 대표 이미지 저장

## 실행 흐름

Scenario Input → Claude 기획 → GPT 텍스트 생성 → JSON Parse → GPT Image 2 이미지 생성 → Notion 페이지 생성 → Markdown 본문 저장 → 이미지 파일 업로드 및 본문 첨부 → 대표 이미지 속성 업데이트

## 제출 파일

- [워크플로우 설명](워크플로우설명.md)
- [워크플로우 구조](워크플로우구조.png)
- [프롬프트 템플릿 및 수정 기록](프롬프트템플릿.md)
- [코랩 세션 리포트](코랩세션리포트.md)
- [블로그](결과물/블로그.md)
- [인스타그램](결과물/인스타그램.md)
- [X(트위터)](결과물/X_트위터.md)
- [대표 이미지](결과물/대표이미지.png)
- [협업 도구 페이지 캡처](결과물/협업도구페이지.png)

## 참고

- 프롬프트 출력은 블로그 제목·본문, 인스타그램 캡션·해시태그, X 단일 게시글 구조로 정리했다.
- 이미지 업로드는 Notion File Upload API를 사용한다.