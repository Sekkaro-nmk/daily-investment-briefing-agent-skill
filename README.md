# Daily Investment Briefing — Agent Skill

매일 한국·미국 시장의 핵심 뉴스를 검색·검증해 "그래서 투자자에게 무슨 의미인가"(시사점) 중심으로
정리한 데일리 투자 브리핑을 생성하는 [Agent Skill](https://agentskills.io)입니다.

## 특징

- **검증 파이프라인**: 사실 표 → 검증 게이트 → 출력 계약. 모든 수치에 출처를 달고, 검증 통과분만 본문에 싣습니다.
- **다관점 분석(페르소나 패널)**: 강세/약세/리스크 관점을 통합해 한쪽으로 단정하지 않는 시사점을 만듭니다.
- **시각화**: 주요 지수·자산 등락률을 가로 막대 차트로(상승 빨강·하락 파랑, 한국 관례).
- **신문형 PDF 내보내기**: `scripts/generate_pdf.py`로 동일 내용을 A4 신문 레이아웃 PDF로 생성합니다.
- 정보 제공 목적이며, 특정 종목 매수·매도를 추천하지 않습니다.

## 구조

```
daily-investment-briefing/
├── SKILL.md                # 메타데이터 + 작업 지침 (필수)
└── scripts/
    └── generate_pdf.py     # 신문형 PDF 생성기 (재사용 템플릿)
```

## 사용 방법

이 스킬은 SKILL.md의 `description`에 적힌 표현(예: "오늘 투자 브리핑", "시장 동향 알려줘")으로 자동 활성화됩니다.

- **Claude.ai / Claude Code**: 커스텀 스킬 업로드 방법은 Anthropic의
  [Using skills in Claude](https://docs.claude.com) 문서를 참고하세요. `daily-investment-briefing/` 폴더를 그대로 올리면 됩니다.
- **PDF 생성 의존성**: `pip install weasyprint matplotlib`. 한글 폰트(Noto Sans CJK 또는 NanumGothic)가 시스템에 있어야 합니다.

## 워치리스트 커스터마이즈

`SKILL.md` 하단의 "관심 종목 & 테마 워치리스트"는 예시입니다. 본인 관심사에 맞게 수정해 사용하세요.

## 라이선스

MIT License (LICENSE 참고).

---
※ 본 스킬이 생성하는 브리핑은 정보 제공 목적이며 투자 자문이 아닙니다. 투자 판단과 책임은 본인에게 있습니다.
