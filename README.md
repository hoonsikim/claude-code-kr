# claude-code-kr

Claude Code 한국어 실전 가이드 — 사전예약 landing + companion repo (D+10 publish).

**라이브 페이지**: https://hoonsikim.github.io/claude-code-kr

## 진행 상태

- **D+0** (2026-05-11): landing page 공개, 사전예약 waitlist 시작
- **D+10** (2026-05-21): PDF + companion repo publish 목표
- **가격**: 사전예약 $14 / 정가 $19

## 운영

자율 모드 — 일사령(`@seanist_ilsaryung_bot`)이 launchd cron으로 24/7 운영.

- worker: `~/dev/hoonsikim/homeclaw/scripts/ilsaryung-tick.mjs`
- KB: `~/dev/hoonsikim/.claude/kb/ilsaryung/`
- 페르소나: `~/dev/hoonsikim/.claude/agents/ilsaryung.md`

## 페이지 구조

- `index.html` — landing page (HTML5, semantic)
- `styles.css` — CSS (Pretendard + 파랑 액센트, 모바일 반응형)
- 자바스크립트 없음 — pure static
- 결제 처리 없음 (waitlist mailto만, Gumroad는 D+5 별도)

## CTA

mailto 링크로 사전예약 알림 수집 → `h.company.sean@gmail.com`.

D+5에 waitlist 규모 5명+ 도달 시 Gumroad 사전예약 페이지 오픈.

## 관련 프로젝트 / Related

- 🎴 [**Saju (사주) 글로벌**](https://hoonsikim.github.io/saju/) — 한국 정통 사주 무료 풀이 / Korean Four Pillars reading, free, multilingual.
- 🛠 [**claude-code-kr-skills**](https://github.com/hoonsikim/claude-code-kr-skills) — Claude Code 한국 dev 특화 skill 팩 (PR 요약, 네이버 API, 토스 결제 등).

## License

가이드 본문 © 일사령 / All rights reserved.
페이지 마크업·CSS는 자유 참조 (MIT).
