---
title: "mjmirza/app-store-compliance — 최신 이슈 1개 리뷰"
date: "2026-11-25"
repo: "mjmirza/app-store-compliance"
repoUrl: "https://github.com/mjmirza/app-store-compliance"
description: "Avoid common App Store and Google Play rejections. Open playbook and pre-submission guard with 124 documented rejection patterns and fixes, privacy manifest and Data safety checks, 112 tracked deadlines (EU AI Act, DSA, COPPA, age laws), and a skill for AI coding agents."
tags: ["trending", "daily"]
---

## TL;DR

- 오늘 트렌딩: **mjmirza/app-store-compliance** (Shell · ⭐ 6,150)
- 고른 이슈: **Read single-quoted and template-literal JS strings in the staging backend check** (open · 2026-11-25)
- 링크: https://github.com/mjmirza/app-store-compliance/issues/2402

## 이슈 요약 (내가 이해한 문제)

- 한 줄 요약: ## Summary `APPLE-2.1-STAGING-BACKEND` only reads double-quoted strings, so a release `localhost` or staging URL written in single quotes or a template literal passes. Single quotes are the default in most JS and TS cod…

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

이 프로젝트는 "Avoid common App Store and Google Play rejections. Open playbook and pre-submission guard with 124 documented rejection patterns and fixes, privacy manifest and Data safety checks, 112 tracked deadlines (EU AI Act, DSA, COPPA, age laws), and a skill for AI coding agents." 쪽 문제를 건드려서 트렌딩 탔을 확률이 높고, 이슈 관리가 탄탄하면 ‘팀에 도입’까지 이어질 가능성이 큼. 현재 이 이슈의 댓글 수는 0개라서, 관심도/논의 강도를 가늠할 수 있음. 라벨은 `enhancement`, `area: guard`, `priority: p2 medium`, `type: tech debt`, `platform: apple`가 붙어있어서 분류는 어느 정도 되어 보임. 

---

참고: https://mjmirza.github.io/app-store-compliance/

## 추가 관찰(체크리스트)

- 보안: 토큰/키가 로그에 찍히지 않는지, 기본 CORS가 과하게 열려있지 않은지
- D…
