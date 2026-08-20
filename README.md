# ORUM · 운동 처방 추론

건강운동관리사를 위한 소크라테스식 운동 처방 추론 도구.
평가 내용과 직접 세운 가설을 입력하면, 멘토가 정답을 건네는 대신 그 가설을 검증하는 질문을 던집니다.

> 감이 아니라, 근거로 움직입니다.
> 명휘찬 · 건강운동관리사 · 연세대학교

---

## 구조

파일 하나(`index.html`)가 전부입니다. 서버도, 빌드도, 의존성도 없습니다.

```
orum-reasoning/
└─ index.html    ← 앱 전체 (HTML + CSS + JS)
```

- **각 사용자가 본인의 Google Gemini API 키를 직접 입력**합니다
- 키는 그 사람의 브라우저 localStorage에만 저장됩니다
- 서버가 없으므로 제작자는 키도, 입력 내용도 볼 수 없습니다
- 사용료는 각자의 무료 할당량에서 차감됩니다 — **배포자에게 비용이 발생하지 않습니다**

## 배포

### GitHub Pages

1. GitHub에서 새 저장소 생성 (예: `orum-reasoning`) — **Public**
2. `index.html`을 업로드하고 커밋
3. 저장소 **Settings → Pages** 이동
4. Source를 **Deploy from a branch**, 브랜치를 **main / (root)** 로 지정하고 Save
5. 1~2분 뒤 `https://<사용자명>.github.io/orum-reasoning/` 에서 열립니다

### Netlify

[app.netlify.com/drop](https://app.netlify.com/drop) 에 `orum-reasoning` 폴더를 통째로 끌어다 놓으면 즉시 URL이 발급됩니다.

### 호스팅 없이

`index.html` 파일을 그대로 전달해도 됩니다. 받는 사람이 더블클릭하면 동일하게 작동합니다.

---

## ⚠️ 절대 하지 말 것

**API 키를 `index.html` 안에 하드코딩하지 마십시오.**

정적 페이지는 누구나 소스를 볼 수 있습니다. 키를 심어두면 그대로 노출되어 할당량이 소진되고, 결제가 연결된 키라면 요금이 청구됩니다.

현재 구조는 각 사용자가 자기 키를 넣도록 되어 있어 이 위험이 없습니다. 이 방식을 유지하십시오.

---

## 수정하기

| 바꾸고 싶은 것 | 찾을 위치 |
|---|---|
| 멘토 인격 · 리포트 구조 · 안전 규칙 | `systemPrompt()` |
| 왼쪽 입력 폼 항목 | `<form id="caseForm">` |
| 관찰 양상 칩 목록 | `const PATTERNS` |
| 하단 빠른 질문 버튼 | `<div class="qa-row">` |
| 브랜드 색상 | `:root` CSS 변수 |
| 모델 우선순위 | `const MODEL_PREFS` |

리포트 톤이나 항목을 바꾸려면 대부분 `systemPrompt()` 하나만 고치면 됩니다.

## 브랜드

ORUM 브랜드 가이드를 따릅니다.

- **아이덴티티 팔레트** (좌측 패널) — Stone `#D8CBB8` · Sand `#EDE6DA` · Clay `#A8987F` · Walnut `#6F6353` · Espresso `#2B2620`
- **콘텐츠 팔레트** (우측 리포트) — Deep Navy `#15455C` · Ice Blue `#D6E7ED` · Brick `#B5524A` · Gray `#8E979B`
- 두 팔레트는 섞지 않습니다. 스톤은 브랜드가 서 있는 자리, 네이비는 브랜드가 말하는 자리입니다.
- 서체 — 영문 Cormorant Garamond, 한글 Noto Sans KR
- 워드마크 자간 `.34em` 고정, 심볼 부착 금지

## 면책

추론 보조 도구입니다. 질병의 진단과 의학적 처치 판단은 의료인의 영역입니다.
이 도구의 출력은 참고 자료이며, 최종 판단의 책임은 사용자에게 있습니다.
