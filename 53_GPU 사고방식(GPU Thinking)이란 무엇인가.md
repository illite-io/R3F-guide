# GPU 사고방식(GPU Thinking)이란 무엇인가

이 단계에서는:

```txt
왜 GPU 개발자는 일반 개발자와
생각 방식 자체가 다른가
```

를 배웁니다.

---

# 왜 GPU 사고방식이 중요한가

R3F/Shader/WebGPU 실력이 깊어질수록:

```txt
GPU 관점 사고
```

가 중요해집니다.

---

# 대부분 개발자 사고방식

보통:

```txt
CPU 중심 사고
```

입니다.

---

# 하지만 GPU는 다름

GPU는:

```txt
병렬 처리 머신
```

입니다.

---

# 이번 단계에서 배우는 것

```txt
Parallelism
SIMD
Data Parallel
Memory Access
Bandwidth
Latency
GPU Friendly Design
```

---

# 가장 중요한 이해

CPU와 GPU는:

```txt
잘하는 일이 다름
```

니다.

---

# CPU 특징

```txt
복잡한 논리 처리 강함
```

.

---

# 예시

```txt
if문
상태 관리
네트워크
브라우저 로직
```

.

---

# GPU 특징

```txt
같은 계산 대량 처리 강함
```

.

---

# 예시

```txt
pixel 계산
vertex 계산
matrix 계산
particle 계산
```

.

---

# 즉 핵심 차이

CPU:

```txt
똑똑한 소수
```

.

---

# GPU

```txt
단순한 다수
```

.

---

# 왜 Shader가 강력한가

```txt
수백만 pixel 동시 계산 가능
```

하기 때문.

---

# GPU 사고 핵심

```txt
반복 계산을 병렬화
```

입니다.

---

# 예시

```txt
particle 100만 개
```

.

---

# CPU 사고

```txt
하나씩 순서대로 처리
```

.

---

# GPU 사고

```txt
동시에 처리
```

.

---

# SIMD란 무엇인가

```txt
Single Instruction Multiple Data
```

입니다.

---

# 의미

```txt
같은 명령을 여러 데이터에 적용
```

.

---

# 왜 GPU와 잘 맞는가

GPU 작업 대부분:

```txt
반복 계산
```

이기 때문.

---

# Fragment Shader 예시

각 pixel마다:

```txt
같은 shader 실행
```

됩니다.

---

# 즉 중요한 것

GPU는:

```txt
대량 uniform 작업
```

강함.

---

# Branch(if문)가 GPU에서 위험한 이유

매우 중요한 개념.

---

# 이유

GPU는:

```txt
같은 흐름 실행 선호
```

.

---

# Branch 많으면

```txt
병렬 효율 감소 가능
```

.

---

# GPU 친화적 사고

```txt
분기 줄이기
```

입니다.

---

# Texture Fetch란 무엇인가

```txt
GPU texture 읽기
```

입니다.

---

# 왜 중요한가

memory access 비용 존재.

---

# GPU는 계산보다

의외로:

```txt
메모리 접근이 병목
```

인 경우 많음.

---

# Bandwidth란 무엇인가

```txt
데이터 전송량
```

입니다.

---

# 왜 중요한가

GPU는:

```txt
엄청난 데이터 이동
```

발생.

---

# Latency란 무엇인가

```txt
응답 지연 시간
```

입니다.

---

# GPU는 latency 숨기기 위해

```txt
엄청난 병렬 처리 사용
```

.

---

# Occupancy란 무엇인가

```txt
GPU 자원 활용률
```

입니다.

---

# 왜 중요한가

GPU idle 상태 줄이기 가능.

---

# GPU Friendly Data란 무엇인가

매우 중요한 개념.

---

# 좋은 데이터 구조

```txt
연속 메모리 구조
```

입니다.

---

# 왜 중요한가

GPU는:

```txt
순차 접근 선호
```

.

---

# Array of Struct vs Struct of Array

GPU 최적화 핵심 주제 중 하나.

---

# SoA가 유리한 경우 많음

```txt
memory coalescing 가능
```

.

---

# Cache란 무엇인가

```txt
빠른 임시 메모리
```

입니다.

---

# 왜 중요한가

메모리 접근 비용 감소 가능.

---

# GPU Cache도 중요

특히:

```txt
texture cache
```

중요.

---

# Overdraw란 무엇인가

```txt
같은 pixel 여러 번 렌더링
```

입니다.

---

# 왜 위험한가

fragment 계산 증가.

---

# Transparent가 비싼 이유

```txt
depth sorting
overdraw 증가
```

때문.

---

# GPU 사고 핵심 중 하나

```txt
안 보이는 것 계산 줄이기
```

입니다.

---

# 그래서 중요한 것

```txt
culling
LOD
instancing
```

.

---

# Instancing 다시 이해

```txt
하나 geometry 반복 처리
```

입니다.

---

# 왜 GPU 친화적인가

같은 데이터 패턴 반복 가능.

---

# Compute Shader와 연결

GPU 사고방식 핵심 분야.

---

# 왜 강력한가

```txt
대량 데이터 병렬 계산 가능
```

.

---

# 예시

```txt
Fluid
Particle
AI Matrix
Simulation
```

.

---

# AI와 GPU 관계

매우 중요.

---

# AI 핵심 연산

```txt
행렬(matrix) 계산
```

입니다.

---

# 왜 GPU가 AI에 강한가

```txt
병렬 수학 계산
```

가능하기 때문.

---

# Tensor Core란 무엇인가

AI 특화 GPU 연산 장치.

---

# GPU 개발자 특징

```txt
수학 + 데이터 흐름 중심 사고
```

합니다.

---

# CPU 개발자와 차이

CPU 개발자는 보통:

```txt
로직 중심 사고
```

.

---

# GPU 개발자는

```txt
데이터 흐름 중심 사고
```

.

---

# Shader 최적화 핵심

```txt
불필요한 계산 제거
```

입니다.

---

# 예시

```txt
복잡한 noise
긴 loop
branch 과다
```

위험.

---

# GPU는 항상 병렬 효율 중요

즉:

```txt
모든 thread가 비슷한 작업
```

선호.

---

# Warp/Wavefront란 무엇인가

GPU thread 그룹.

---

# 왜 중요한가

같이 실행되는 단위.

---

# Divergence란 무엇인가

```txt
thread 흐름 분기
```

입니다.

---

# 왜 위험한가

병렬 효율 감소.

---

# GPU 사고방식 핵심 요약

```txt
같은 작업
많은 데이터
병렬 처리
```

입니다.

---

# CPU → GPU 역할 분리 중요

추천 구조:

## CPU

```txt
상태 관리
입력
게임 로직
```

.

---

# GPU

```txt
렌더링
대량 계산
visual simulation
```

.

---

# 왜 중요한가

잘못 분리하면:

```txt
성능 낭비
```

발생.

---

# WebGPU 시대 중요성 증가 가능성

앞으로는:

```txt
GPU compute 활용 증가
```

가능성 큼.

---

# 미래 방향

```txt
AI
Simulation
Visualization
```

모두 GPU 중심 가능성.

---

# 당신에게 특히 중요한 이유

현재 관심사:

```txt
AI
데이터
실시간 시각화
```

모두:

```txt
GPU 사고방식과 연결
```

됩니다.

---

# 예시 가능성

```txt
실시간 금융 GPU visualization
```

.

---

# 또는

```txt
에너지 flow simulation
```

.

---

# 왜 강력한가

```txt
대량 데이터 실시간 처리 가능
```

.

---

# 좋은 GPU 개발자 특징

```txt
왜 느린지 이해 가능
```

합니다.

---

# 즉 중요한 것

```txt
병목 위치 파악
```

입니다.

---

# 그리고 마지막 핵심

GPU는 단순 그래픽 카드가 아니라:

```txt
병렬 계산 머신
```

입니다.

---

# 결국 중요한 것

GPU 사고방식은:

```txt
데이터를 병렬적으로 어떻게 처리할 것인가
```

입니다.

---

# 이번 단계 핵심 정리

```txt
CPU와 GPU는 역할이 다름
GPU는 병렬 처리 머신
Shader는 대량 pixel 계산
Branch/divergence는 위험
Memory access 매우 중요
Instancing/LOD/culling 중요
GPU 사고는 데이터 흐름 중심
미래는 GPU + AI + Simulation 가능성 큼
