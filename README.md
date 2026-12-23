# korean-work-skills

한국 직장인을 위한 AI 스킬(Agent Skills, SKILL.md)입니다. Claude(claude.ai, Claude Code)에 설치하면 한국 회사 문서 양식과 높임말 규칙에 맞춰 씁니다.

Agent Skills for Korean office work. Install them in Claude to write Korean business documents in the right format and with correct honorifics.

## 무료 스킬

| 스킬 | 하는 일 |
|---|---|
| [kr-business-email](skills/kr-business-email/SKILL.md) | 요청, 독촉, 사과, 거절, 일정 조율 같은 업무 메일을 상대(상사, 고객, 협력사)에 맞는 높임 수준으로 쓰고, 잘못 쓴 높임말("결제하실게요" 등)을 바로잡습니다 |

실제 실행 예시: [입력](examples/input.txt) → [출력](examples/output.md). 지어낸 회사를 넣어 Claude Code에서 실행했고, 출력은 고치지 않았습니다.

## 설치

**claude.ai** (Free 요금제 포함)
1. 설정 > 기능에서 **코드 실행 및 파일 생성**을 켭니다.
2. `skills/kr-business-email` 폴더를 ZIP으로 묶어 **Plugins > Add > Upload plugin**에 올립니다. 화면에 Customize가 보이면 Customize > Skills > Upload a skill로 올립니다.
3. 새 대화에서 "거래처에 납품 지연 사과 메일 써줘"처럼 요청합니다.

**Claude Code**
```bash
git clone https://github.com/KYOOBAEKLEE/korean-work-skills
cp -R korean-work-skills/skills/kr-business-email ~/.claude/skills/
```

**ChatGPT**: `SKILL.md`에서 맨 위 `---` 두 줄 사이를 뺀 본문을 프로젝트 지침 칸에 붙여 넣으면 같은 규칙으로 씁니다.

## 유료 스킬 팩
모두 Claude 스킬 + ChatGPT 지침판 + 실제 실행 예시가 들어 있습니다. 국내 결제처는 준비 중입니다.

- **직장인 문서 스킬 팩** ($9): 이 메일 스킬에 개조식 보고서, 회의록, 주간보고, 품의서(금액 자동 검산)를 더한 5종 — https://kyoobaek.gumroad.com/l/korean-office-skills
- **급여·세금 계산 스킬 팩** ($9): 원천징수 3.3%·8.8%, 4대보험, 연차, 퇴직금 계산 스크립트 4종(2027 요율, 출처 표기) — https://kyoobaek.gumroad.com/l/korean-payroll-tax-skills
- **온라인 판매자 스킬 팩** ($9): 상세페이지, 상품명, 리뷰 답글, 블로그, 인스타 캡션 5종 + 광고 금지 표현 검사 스크립트 — https://kyoobaek.gumroad.com/l/korean-online-seller-skills

## 라이선스
MIT 라이선스입니다. 이 저장소의 스킬은 자유롭게 쓰고, 고치고, 나눌 수 있습니다.
