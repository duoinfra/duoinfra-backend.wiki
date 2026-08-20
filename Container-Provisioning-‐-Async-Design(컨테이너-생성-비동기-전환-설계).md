# Container Provisioning - Async Design

## 배경

기존 provision()은 CREATING 저장 → 자원 예약 → Docker 생성(SSH) → DB 확정까지
하나의 요청-응답 안에서 동기로 처리됨. 이 경우 다음 문제가 있음:

- 외부 호출(SSH)과 DB 트랜잭션을 원자적으로 묶을 수 없음 (#26에서 이미 확인)
- 사용자가 Docker 생성이 끝날 때까지 응답을 기다려야 함 (SSH라 느림)
<img width="2720" height="2480" alt="container_async_provision_flow" src="https://github.com/user-attachments/assets/fd926698-5776-4a41-9bc7-10f0bd4aa72b" />

- 실제 클라우드(AWS EC2 등)는 즉시 pending 응답 후 백그라운드에서 처리하는 방식을 씀

## 설계 방향

**동기 구간** (사용자가 기다리는 짧은 시간)
1. CREATING 상태로 저장
2. 자원 예약 (비관적 락, 최대 2회 재시도)
3. 트랜잭션 커밋 후 즉시 응답 반환 (status: CREATING)

**비동기 구간** (트랜잭션 커밋 후 백그라운드)
4. Docker 컨테이너 생성 시도 (@Async + @TransactionalEventListener(AFTER_COMMIT))
5. 성공 → activateContainer (RUNNING)
6. 실패 → release + markCreateFailed (CREATE_FAILED)

**클라이언트**
7. GET /api/servers/{id} 폴링으로 최신 상태 확인

## 핵심 설계 포인트

- **@Async는 "비동기+블로킹"**: 요청 스레드는 안 기다리지만, 작업 스레드는 Docker/DB 호출 동안 블로킹됨. 진짜 논블로킹(WebFlux)과는 다름
- **AFTER_COMMIT 필수**: 트랜잭션 커밋 전에 비동기 작업이 먼저 DB를 조회하면 레이스 컨디션 발생
- **Self-invocation 문제 재발 주의**: @Async도 같은 클래스 내부 호출이면 무시됨 (#26에서 배운 것과 동일한 원리) → 별도 Bean으로 분리 필요

## 이중 실패 대응 (release도 markCreateFailed도 실패하는 경우)

컨테이너가 영원히 CREATING으로 남는 것을 막기 위해 재조정 스케줄러 도입:

1. @Scheduled로 주기적으로(1분마다) 5분 이상 CREATING인 컨테이너 탐지
2. 실물(Docker) 확인 후 실제 상태에 맞게 DB 재조정
   - 실제로 있으면 → activateContainer로 뒤늦게 확정
   - 실제로 없으면 → release + markCreateFailed로 진짜 실패 확정
3. 재조정 자체도 실패하면 → CRITICAL 로그로 남겨 Grafana/Loki 알림 연계

목표는 100% 자동 복구가 아니라, "자동 복구를 최대한 시도하되 안 되면 반드시 사람에게 알리는 것"

## 관련 이슈

#50 (자원 예약 락 전략) 완료 후 도출된 설계. #47/#51(Partial Write 대응, 보상 트랜잭션)
범위에 재조정 스케줄러를 포함시킬 예정.

브랜치: feature/50-async-provision (feature/50-resource-lock에서 분기)