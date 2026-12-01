# 인천공항 스마트 면세점 구축 — Portfolio

Figma 디자인(port_최영일 / node 37:2699 "ICN")을 HTML/CSS/JS로 퍼블리싱한 포트폴리오 페이지입니다.

- **1920 고정 스테이지**: 1920 모니터에서 1:1, 더 넓은 화면은 가운데 정렬(확대 없음), 1920 미만은 비율 그대로 축소
- **텍스트는 실제 텍스트**: 히어로 소개, Design Strategy · Concept · Principles(원·필 형태는 CSS), 섹션 설명과 캡션
- **모바일 화면 16종**: 폰 테두리 바깥을 투명 처리하고 Figma 원래 그림자를 PNG 알파로 보존 → 흰 배경·사진 배경 모두 디자인과 동일. 표시 크기에 맞춘 1x/2x
- **모션** (우아한형제들 퍼블리싱과 동일): 히어로 이미지 scale-in, 요소별 scroll reveal(아래 60px → 제자리 페이드), 같은 줄 화면은 순서대로
- 호버 효과 없음, `prefers-reduced-motion` 대응

## 실행

정적 파일이므로 `index.html`을 열거나 로컬 서버로 확인합니다.

```
python -m http.server 8000
```
