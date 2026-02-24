# Team TIL Guide

본 문서는 팀원 6명이 공통 형식으로 TIL(Today I Learned)을 작성하기 위한 표준 가이드입니다.
감상문이 아닌 **문제 해결 기록과 개념 정리**를 남기는 것이 목적입니다.


## 작성 규칙

- 유형 3개 중 택 1 (트러블슈팅 / 개념 정리 / 구현 기록)
- 한 줄 요약 필수
- 코드는 실제 실행한 것만
- "재미있었다", "어려웠다", "아마", "대충" 금지
- 파일명: `YYYY-MM-DD-주제.md`

---

## 템플릿 + 예시
> 1. [트러블슈팅](#1-트러블슈팅)
> 2. [개념 정리](#2-개념-정리)
> 3. [구현 기록](#3-구현-기록)

### 1. 트러블슈팅

**템플릿**
```markdown
# YYYY.MM.DD — [문제 한 줄]

## 문제
- 뭘 하려 했는데 뭐가 안 됐다

## 원인
- 왜 안 됐는지

## 해결
- 어떻게 해결했는지 (코드 포함)

## 배운 점
- 핵심 인사이트

> 한 줄 요약
```

**예시**
```markdown
# 2026.02.24 — nvidia-smi CUDA 버전과 실제 설치 버전이 다른 문제

## 문제
- CUDA 12.9를 설치했는데 nvidia-smi에서 CUDA 13.1로 표시됨
- nvcc --version 실행 시 명령어 인식 안 됨

## 원인
- nvidia-smi의 CUDA Version은 드라이버가 지원 가능한 최대 버전이지, 설치된 Toolkit 버전이 아님
- Toolkit 설치 후 터미널 재시작을 안 해서 nvcc가 PATH에 반영 안 됨

## 해결
터미널 재시작 후 확인:
nvcc --version  → Cuda compilation tools, release 12.9

확인 방법 구분:
- nvidia-smi → 드라이버 기준 (지원 가능한 최대)
- nvcc --version → 실제 설치된 Toolkit 기준

## 배운 점
- 드라이버 버전 ≠ Toolkit 버전. 확인 명령어도 다르다.
- PATH 문제는 세션 적용과 영구 적용이 다르다.

> nvidia-smi와 nvcc는 다른 것을 보여준다. 드라이버와 Toolkit을 구분하자.
```

---

### 2. 개념 정리

**템플릿**
```markdown
# YYYY.MM.DD — [개념명]

## 이게 뭔가
- 한 줄 정의

## 왜 쓰나
- 안 쓰면 뭐가 문제인지

## 핵심
- 구조적으로 정리

## 예시
- 코드 또는 사용 사례

> 한 줄 요약
```

**예시**
```markdown
# 2026.02.25 — JWT Refresh Token Rotation

## 이게 뭔가
- Access Token 재발급 시 Refresh Token도 매번 새로 발급하는 방식

## 왜 쓰나
- Refresh Token 탈취되면 공격자가 무한히 Access Token 발급 가능
- RTR이면 탈취된 토큰은 1회 사용 후 무효화됨

## 핵심
1. RT로 재발급 요청 → 새 AT + 새 RT 발급
2. 이전 RT 즉시 폐기
3. 폐기된 RT로 요청 오면 → 탈취 간주 → 해당 유저 전체 토큰 무효화

## 예시
정상: RT_v1로 재발급 → RT_v1 폐기, RT_v2 발급
탈취: 공격자가 RT_v1 사용 → 이미 폐기됨 → 탈취 감지 → 전체 세션 종료

> RTR은 Refresh Token을 1회용으로 만들어서 탈취 피해를 최소화하는 방식이다.
```

---

### 3. 구현 기록

**템플릿**
```markdown
# YYYY.MM.DD — [기능명]

## 뭘 만들었나
- 기능 설명

## 왜 이렇게
- 설계 판단 근거

## 핵심 코드
- 주요 코드 + 설명

## 개선할 것
- 있으면

> 한 줄 요약
```

**예시**
```markdown
# 2026.02.26 — WebSocket STOMP 실시간 알림

## 뭘 만들었나
- 스캔 진행률을 클라이언트에 실시간 전달하는 WebSocket 엔드포인트
- 스캔 ID별 구독 채널 분리

## 왜 이렇게
- 폴링: 1초마다 GET 요청 → 서버 부하 + 불필요한 트래픽
- SSE: 단방향은 되지만 재연결 시 상태 복원 번거로움
- WebSocket STOMP: 구독 기반 채널 분리가 자연스럽고, Spring 공식 지원

## 핵심 코드
messagingTemplate.convertAndSend(
    "/topic/scan/" + scanId,
    new ScanProgress(scanId, percent, currentStep));

클라이언트는 /topic/scan/{scanId}를 구독하면 자기 스캔만 받는다.

## 개선할 것
- SimpleBroker는 서버 재시작 시 구독 정보 소실. 운영 시 RabbitMQ STOMP 브로커 필요.

> WebSocket STOMP로 스캔별 구독 채널을 분리해 실시간 진행률을 구현했다.
```