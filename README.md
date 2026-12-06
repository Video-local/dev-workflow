# dev-workflow

하이라이트 스튜디오 레포 3개(analyzer, api, ui)를 다루는 **Claude Code 플러그인**과, 그 스킬을 AI가 제때 고르는지 **평가하고 개선하는 도구**입니다.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![Claude Code](https://img.shields.io/badge/Claude%20Code-D97757?style=flat&logo=anthropic&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat&logo=githubactions&logoColor=white)

- **기간**: 2026.11 · 개인 프로젝트

## 왜 만들었나

레포 3개를 오가는 작업(로컬 실행, 경기 등록, 엔드포인트 추가)을 매번 설명하지 않으려고 절차를 스킬로 만들었습니다. 그런데 AI가 스킬을 써야 할 때 쓰지 않고 바로 명령부터 실행하는 경우가 많았습니다. 그래서 스킬을 **제대로 고르는지 재는 평가**와, 틀린 사례로 설명을 고치는 **자동 개선**을 만들었습니다.

## 스킬

| 스킬 | 하는 일 |
| --- | --- |
| `local-up` | ui · api · analyzer · MinIO를 한 번에 띄우고 끄기 |
| `import-game` | op.gg 경기 정보와 분석 결과를 api DB에 등록 |
| `add-endpoint` | 엔드포인트를 추가·변경할 때 세 레포를 같이 고치기 |
| `add-stage` | analyzer에 분석 단계 추가 |
| `run-tests` | 세 레포 테스트를 컨테이너 안에서 돌리고 실패만 보기 |
| `rebundle` | 단계를 다시 돌리지 않고 결과를 다시 묶어 저장 |

## 선택 평가

- 스킬마다 **써야 하는 요청**과 **쓰면 안 되는 요청**을 만들고 개선용(train)·검증용(val)으로 나눔
- 요청마다 `claude -p`를 해당 레포에서 실행해 **첫 도구 호출만** 보고 판정. 첫 호출이 스킬이 아니면 놓친 것으로 봄
- 스킬 대신 실행한 첫 명령을 기록해 왜 놓쳤는지 확인

### 결과 (Sonnet)

| 시점 | 실행 | 정확도 | add-endpoint | import-game | local-up |
| --- | --- | --- | --- | --- | --- |
| 처음 | 90 | 80% | 33% (4/12) | 50% (3/6) | 100% (2/2) |
| 레포 CLAUDE.md에 "스킬 먼저" 안내 | 36 | 94% | 100% | 100% | 83% |
| 어려운 요청 18개 추가 | 106 | **98% (104/106)** | 90% (18/20) | 100% | 100% |

스킬별 숫자는 써야 할 때 고른 비율(재현율)입니다. 놓친 경우는 전부 "스킬 대신 Bash·Read부터" 형태였고, 원인은 레포 CLAUDE.md 안내와 스킬 설명이 겹친 데 있었습니다.

## 자동 개선

1. 틀린 요청과 지난 시도 기록을 주고 LLM에게 원인과 새 설명을 받음
2. 기준에서 틀렸던 요청만 1번씩 다시 잼. 하나도 안 고쳐지면 기각
3. 그 스킬을 **쓰면 안 되는** 요청을 1번씩 잼. 스킬을 고르면 기각 (설명을 넓히다 생기는 오선택 방지)
4. 둘 다 통과하면 채택하고 PR. 전체 회귀는 채택된 안에만 머지 전에 한 번

수정안마다 전체 평가를 돌리지 않아, 시도 한 번이 최대 약 10번 실행(입력 약 33만 토큰)으로 끝납니다. 수정안을 만드는 쪽에는 검증용 요청을 보여 주지 않습니다.

## 그 밖의 도구

- **사용 기록**: 훅이 스킬 이름·성공 여부·걸린 시간·토큰 수만 기록 (요청 문장과 대화는 남기지 않음)
- **유지·정리 분류**: 사용 기록과 평가 결과로 스킬을 유지 / 개선 / 비활성화 후보로 나눈 보고서 ([POLICY.md](POLICY.md))
- **화면에서 실행**: video-ui `/skills/`에서 평가를 요청하면 맥의 실행기가 가져가 돌림 (기본은 꺼짐)
- **CI**: 모델을 부르지 않고 매니페스트·SKILL.md·테스트 요청 형식을 검사

## 설치

```bash
claude plugin marketplace add Video-local/dev-workflow --scope project
claude plugin install esports-dev@esports --scope project
```

평가 실행 방법, 실행기, 결과 파일 규칙은 [docs/DEVELOPMENT.md](docs/DEVELOPMENT.md)에 있습니다.
