---
title: "mlflow/mlflow — 최신 이슈 1개 리뷰"
date: "2026-12-24"
repo: "mlflow/mlflow"
repoUrl: "https://github.com/mlflow/mlflow"
description: "The open source AI engineering platform for agents, LLMs, and ML models. MLflow enables teams of all sizes to debug, evaluate, monitor, and optimize production-quality AI applications while controlling costs and managing access to models and data."
tags: ["trending", "daily"]
---

## TL;DR

- 오늘 트렌딩: **mlflow/mlflow** (Python · ⭐ 29,799)
- 고른 이슈: **[DOC-FIX]`ConversationSimulator`'s default user model `openai:/gpt-5` is refused by OpenAI since 11 Dec 2026; the defau** (closed · 2026-12-24)
- 링크: https://github.com/mlflow/mlflow/issues/29422

## 이슈 요약 (내가 이해한 문제)

- 한 줄 요약: ### PR policy _No response_ ### URL(s) with the issue Reproduced while checking the current main branch: Reproduced while checking the current main branch: } sim = ConversationSimulator(test_cases=[{"goal": "Learn about…

## 왜 이게 중요함

- 사용자 경험/신뢰에 바로 영향 줄 수 있는 유형인지 체크
- 유지보수 관점에서: 비슷한 이슈가 반복되면 제품/라이브러리 채택 비용이 급상승

## 빠른 분석

- 재현 가능성: 이슈 본문이 구체적이면 **해결 속도**가 빨라짐
- 영향 범위: 코어 기능/빌드/배포를 깨면 우선순위가 급상승
- 커뮤니케이션: 라벨/템플릿/로그 요구가 잘 되어 있으면 건강한 레포

## 내가 제안하는 다음 액션

1) 이슈 템플릿대로 재현 절차 + 로그/버전 정보 보강
2) 최소 재현 리포(MRE) 있으면 바로 붙이기
3) 원인 후보를 2~3개로 좁혀서(최근 커밋/릴리즈, 환경 차이, breaking change) 확인

## 개인 의견

이 프로젝트는 "The open source AI engineering platform for agents, LLMs, and ML models. MLflow enables teams of all sizes to debug, evaluate, monitor, and optimize production-quality AI applications while controlling costs and managing access to models and data." 쪽 문제를 건드려서 트렌딩 탔을 확률이 높고, 이슈 관리가 탄탄하면 ‘팀에 도입’까지 이어질 가능성이 큼. 현재 이 이슈의 댓글 수는 2개라서, 관심도/논의 강도를 가늠할 수 있음. 라벨은 `bug`, `area/docs`, `triage: already-fixed`가 붙어있어서 분류는 어느 정도 되어 보임. 

---

참고: https://mlflow.org

## 추가 관찰(체크리스트)

- 보안: 토큰/키가 로그에 찍히지 않는지, 기본 CORS가 과하게 열려있지 않은지
- DX: 이슈 템플릿에 버전/OS/재현 단계가 잘 유도되는지
- 품질: 관련 테스트가 있는지(없으면 최소 재현 테스트부터 추가)
- 운영: 라벨링/tria…
