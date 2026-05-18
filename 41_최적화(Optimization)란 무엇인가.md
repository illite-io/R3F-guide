# 최적화(Optimization)란 무엇인가

이 단계에서는:

```txt
R3F/Three.js 실무에서 가장 중요한 영역 중 하나인
성능 최적화
```

를 배웁니다.

---

# 왜 최적화가 중요한가

3D는 기본적으로:

```txt
매우 무거운 기술
```

입니다.

---

# 즉 중요한 것

```txt
예쁜 그래픽
+
좋은 FPS
```

둘 다 필요.

---

# 이번 단계에서 배우는 것

```txt
FPS
Draw Call
Instancing
LOD
Frustum Culling
Texture Optimization
Shader Optimization
Memory Optimization
```

---

# 가장 중요한 현실

좋은 3D 개발자는:

```txt
왜 느린지 이해 가능
```

합니다.

---

# FPS란 무엇인가

```txt
초당 프레임 수
```

입니다.

---

# 예시

```txt
60 FPS
```

의미:

```txt
1초에 60번 화면 갱신
```

.

---

# 왜 중요한가

FPS 낮으면:

```txt
끊겨 보임
```

.

---

# VR에서는 더 중요

낮은 FPS는:

```txt
멀미 위험
```

존재.

---

# 실무 목표

보통:

```txt
60 FPS 이상
```

목표.

---

# 가장 먼저 확인해야 하는 것

```txt
CPU 병목인가?
GPU 병목인가?
```

입니다.

---

# CPU 병목 특징

```txt
draw call 많음
로직 많음
physics 많음
```

.

---

# GPU 병목 특징

```txt
shader 무거움
fragment 계산 많음
postprocessing 과함
```

.

---

# Draw Call 다시 이해

GPU 렌더 요청 횟수.

---

# 왜 중요한가

draw call 많으면:

```txt
CPU 부담 증가
```

.

---

# 예시

```txt
mesh 1000개
=
draw call 1000 가능성
```

.

---

# 가장 유명한 최적화

```txt
Instancing
```

입니다.

---

# Instancing이란 무엇인가

```txt
같은 mesh를 한 번에 렌더링
```

입니다.

---

# 왜 강력한가

```txt
draw call 대폭 감소
```

가능.

---

# 대표 예시

```txt
나무
잔디
particle
군중
```

.

---

# InstancedMesh 예시

```jsx
<instancedMesh />
```

.

---

# LOD란 무엇인가

```txt
Level Of Detail
```

입니다.

---

# 의미

```txt
멀수록 단순 모델 사용
```

.

---

# 왜 중요한가

멀리 있는 객체는:

```txt
디테일 안 보임
```

.

---

# 즉 중요한 것

```txt
불필요한 계산 제거
```

.

---

# Frustum Culling 다시 이해

카메라 밖 객체 제거.

---

# 왜 중요한가

안 보이는 객체는:

```txt
렌더링 불필요
```

.

---

# Occlusion Culling이란 무엇인가

```txt
다른 물체 뒤 객체 제거
```

입니다.

---

# 왜 중요한가

대규모 scene 최적화 가능.

---

# Geometry 최적화란 무엇인가

```txt
vertex 수 감소
```

입니다.

---

# 왜 중요한가

vertex 많을수록:

```txt
GPU 계산 증가
```

.

---

# 실무 핵심 감각

보통:

```txt
과한 모델 품질 불필요
```

.

---

# Texture 최적화 매우 중요

왜냐하면:

```txt
GPU 메모리 많이 사용
```

하기 때문.

---

# Texture 해상도 주의

```txt
4K texture 여러 장
```

매우 위험.

---

# 추천 Texture 크기

보통:

```txt
1024
2048
```

많이 사용.

---

# KTX2란 무엇인가

매우 중요한 texture 압축 방식.

---

# 왜 중요한가

```txt
GPU 친화적 압축
```

가능.

---

# 결과

```txt
메모리 감소
로딩 속도 감소
```

.

---

# Shader 최적화란 무엇인가

```txt
fragment 계산 줄이기
```

입니다.

---

# 위험한 것

```txt
복잡한 loop
과도한 noise
많은 branch
```

.

---

# Branch란 무엇인가

```txt
if문 분기
```

입니다.

---

# 왜 GPU에서 위험한가

병렬 처리 효율 감소 가능.

---

# Postprocessing 왜 비싼가

fullscreen fragment 계산 때문.

---

# 특히 위험한 효과

```txt
Blur
DOF
SSAO
```

.

---

# Bloom도 주의 필요

Glow는 예쁘지만:

```txt
비용 존재
```

.

---

# Shadow 최적화 매우 중요

Shadow는:

```txt
scene 추가 렌더링
```

필요.

---

# 즉 비용 큼

특히:

```txt
많은 light shadow
```

위험.

---

# 실무 추천

```txt
shadow 최소화
```

.

---

# Dynamic Shadow vs Baked Shadow

## Dynamic

실시간 계산.

---

# Baked

미리 texture 저장.

---

# 왜 baked 사용하는가

```txt
성능 매우 좋음
```

.

---

# Lightmap이란 무엇인가

```txt
조명 미리 구운 texture
```

입니다.

---

# 왜 게임에서 많이 사용하는가

실시간 조명 비용 감소.

---

# Memory Leak이란 무엇인가

매우 위험한 문제.

---

# 의미

```txt
사용 안 하는 메모리 계속 유지
```

.

---

# Three.js에서 자주 발생

geometry/material dispose 안 하면 위험.

---

# dispose 중요한 이유

GPU 메모리 해제 필요.

---

# 예시

```js
geometry.dispose();
material.dispose();
```

---

# React에서 주의점

컴포넌트 반복 생성 시:

```txt
resource 누적 가능
```

.

---

# useMemo 중요한 이유

```txt
불필요 객체 재생성 방지
```

.

---

# useFrame 최적화 중요

매 프레임 실행되므로:

```txt
무거운 계산 위험
```

.

---

# 실무 추천

```txt
frame마다 state 업데이트 최소화
```

.

---

# 왜 위험한가

React rerender 발생 가능.

---

# React state와 3D 차이

3D는:

```txt
imperative 방식 더 효율적
```

인 경우 많음.

---

# Object Pooling이란 무엇인가

```txt
객체 재사용
```

입니다.

---

# 왜 중요한가

GC 부담 감소 가능.

---

# Particle에서 자주 사용

매 프레임 생성/삭제 위험.

---

# Garbage Collection 문제란 무엇인가

```txt
메모리 정리 순간 끊김
```

발생 가능.

---

# Mobile 최적화 매우 중요

모바일 GPU는:

```txt
성능 제한 큼
```

.

---

# 특히 위험한 것

```txt
고해상도
과도한 postprocessing
많은 transparent
```

.

---

# Transparent가 비싼 이유

```txt
depth sorting 필요
```

.

---

# Overdraw란 무엇인가

```txt
같은 픽셀 여러 번 그림
```

입니다.

---

# 왜 위험한가

fragment 계산 증가.

---

# 특히 particle 위험

겹치는 transparent 많음.

---

# Spector.js란 무엇인가

매우 중요한 분석 도구.

---

# 역할

```txt
draw call 분석
shader 분석
texture 분석
```

.

---

# Stats 패널도 중요

```jsx
<Stats />
```

.

---

# 확인 가능한 것

```txt
FPS
memory
frame time
```

.

---

# CPU vs GPU 사고 중요

CPU:

```txt
로직 처리
```

.

---

# GPU

```txt
픽셀 계산
```

.

---

# 즉 최적화 핵심

```txt
병목 위치 찾기
```

입니다.

---

# Premature Optimization 위험

너무 초반부터:

```txt
과도한 최적화 집착
```

위험.

---

# 실무 추천 흐름

```txt
먼저 완성
→ profiling
→ 병목 해결
```

.

---

# Profiling이란 무엇인가

```txt
성능 분석
```

입니다.

---

# 가장 중요한 실무 감각

```txt
느린 이유를 수치로 확인
```

입니다.

---

# 감으로 최적화 위험

```txt
잘못된 병목 추측 가능
```

.

---

# WebGPU 시대 최적화

앞으로는:

```txt
GPU compute 최적화
```

더 중요 가능성 있음.

---

# 하지만 지금 가장 중요한 것

```txt
draw call
texture
shader cost
```

이해.

---

# 좋은 개발자 특징

```txt
효과보다 FPS 먼저 생각 가능
```

.

---

# 결국 중요한 것

최적화는 단순 속도 문제가 아니라:

```txt
좋은 사용자 경험
```

입니다.

---

# 이번 단계 핵심 정리

```txt
FPS는 사용자 경험 핵심
Draw Call 최적화 매우 중요
Instancing은 대표 최적화 기법
Texture/Shader 비용 주의
Postprocessing은 비쌈
Shadow 비용 매우 큼
dispose/useMemo 중요
모바일 최적화 매우 중요
좋은 최적화는 병목 분석부터 시작
