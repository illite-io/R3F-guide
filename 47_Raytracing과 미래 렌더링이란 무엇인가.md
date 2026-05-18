# Raytracing과 미래 렌더링이란 무엇인가

이 단계에서는:

```txt
현대 그래픽의 핵심 기술인
Raytracing과 미래 렌더링 흐름
```

를 배웁니다.

---

# 왜 Raytracing이 중요한가

현재 그래픽 산업은 점점:

```txt
현실 같은 빛 표현
```

을 목표로 발전 중입니다.

---

# 기존 렌더링 한계

기존 실시간 렌더링은 대부분:

```txt
가짜(light hack)
```

기반.

---

# 예시

```txt
Shadow Map
Reflection Map
Fake AO
Screen Space Effect
```

.

---

# 왜 사용했는가

진짜 빛 계산은:

```txt
너무 무거웠기 때문
```

.

---

# 이번 단계에서 배우는 것

```txt
Raytracing
Path Tracing
Global Illumination
Reflection
Refraction
BVH
Denoising
Hybrid Rendering
```

---

# 가장 중요한 이해

Raytracing은:

```txt
빛 경로를 추적하는 렌더링
```

입니다.

---

# Rasterization과 차이

기존 GPU 렌더링:

```txt
triangle → pixel 변환
```

중심.

---

# Raytracing

```txt
빛 광선(ray) 추적
```

중심.

---

# 핵심 아이디어

카메라에서:

```txt
광선(ray) 발사
```

합니다.

---

# 그리고

```txt
어디에 부딪히는지 계산
```

.

---

# 결과

```txt
더 현실적인 빛 표현 가능
```

.

---

# Reflection이란 무엇인가

```txt
반사
```

입니다.

---

# 기존 Reflection 문제

보통:

```txt
가짜 반사
```

많이 사용.

---

# Raytracing 장점

```txt
진짜 반사 계산 가능
```

.

---

# Refraction이란 무엇인가

```txt
빛 굴절
```

입니다.

---

# 예시

```txt
유리
물
다이아몬드
```

.

---

# 왜 현실감 증가하는가

빛 이동을:

```txt
실제처럼 계산
```

하기 때문.

---

# Shadow도 달라짐

Raytracing shadow는:

```txt
더 자연스러운 soft shadow
```

가능.

---

# Global Illumination(GI)이란 무엇인가

매우 중요한 렌더링 개념.

---

# 의미

```txt
빛 반사까지 계산
```

입니다.

---

# 기존 방식 문제

대부분 direct light 중심.

---

# 현실에서는

빛은:

```txt
벽에 반사되고 퍼짐
```

.

---

# GI 장점

```txt
현실적인 공간 조명 가능
```

.

---

# Color Bleeding이란 무엇인가

```txt
색 반사 현상
```

입니다.

---

# 예시

```txt
빨간 벽 옆 바닥이 붉게 보임
```

.

---

# 왜 발생하는가

빛이:

```txt
색 정보까지 반사
```

하기 때문.

---

# Path Tracing이란 무엇인가

매우 고급 렌더링 방식.

---

# 의미

```txt
빛 경로를 여러 번 추적
```

입니다.

---

# 왜 현실적인가

```txt
반사
굴절
간접광
```

모두 계산 가능.

---

# 하지만 문제

```txt
계산량 매우 큼
```

.

---

# Noise가 발생하는 이유

샘플 수 부족 때문.

---

# Sample이란 무엇인가

```txt
빛 계산 횟수
```

입니다.

---

# 왜 sample 많을수록 좋은가

```txt
더 정확한 결과
```

가능.

---

# 하지만 비용 증가

```txt
GPU 계산량 증가
```

.

---

# Denoising이란 무엇인가

매우 중요한 현대 기술.

---

# 의미

```txt
noise 제거 알고리즘
```

입니다.

---

# 왜 중요한가

Path Tracing noise 감소 가능.

---

# AI Denoising도 존재

현재 GPU 산업 핵심 기술 중 하나.

---

# NVIDIA DLSS란 무엇인가

AI 기반 업스케일링 기술.

---

# 왜 혁신적이었는가

```txt
낮은 해상도 렌더
→ AI 업스케일
```

가능.

---

# 결과

```txt
성능 증가
```

.

---

# Raytracing 왜 GPU가 중요한가

광선 계산량이:

```txt
엄청나게 많음
```

.

---

# RTX GPU란 무엇인가

```txt
Raytracing 전용 코어 포함 GPU
```

입니다.

---

# RT Core 역할

```txt
ray intersection 계산 가속
```

.

---

# BVH란 무엇인가

매우 중요한 Raytracing 구조.

---

# 의미

```txt
Bounding Volume Hierarchy
```

입니다.

---

# 왜 필요한가

모든 객체와 충돌 검사하면:

```txt
계산 폭발
```

.

---

# BVH 역할

```txt
빠른 충돌 후보 탐색
```

입니다.

---

# 왜 혁신적인가

Raytracing 속도 크게 향상 가능.

---

# Hybrid Rendering이란 무엇인가

```txt
Rasterization + Raytracing 혼합
```

입니다.

---

# 왜 많이 사용하는가

완전 Raytracing은:

```txt
너무 비쌈
```

.

---

# 그래서 현실적인 방식

```txt
일부만 Raytracing 적용
```

.

---

# 예시

```txt
reflection만 raytracing
shadow만 raytracing
```

.

---

# Unreal Engine 5도 Hybrid 사용

대표적 현대 엔진 구조.

---

# Lumen이란 무엇인가

Unreal의 GI 시스템.

---

# 핵심 목표

```txt
실시간 글로벌 일루미네이션
```

.

---

# Nanite란 무엇인가

```txt
초고밀도 geometry 렌더링 기술
```

입니다.

---

# 왜 중요한가

LOD 관리 부담 감소 가능.

---

# 미래 렌더링 흐름

점점:

```txt
실시간 영화 수준
```

지향 가능성 있음.

---

# 하지만 중요한 현실

아직도:

```txt
성능 비용 매우 큼
```

.

---

# 그래서 최적화 중요

```txt
Hybrid
Upscaling
Denoising
```

핵심.

---

# WebGPU와 연결 가능

미래 브라우저에서도:

```txt
고급 렌더링 강화 가능성
```

존재.

---

# 하지만 현재 브라우저 현실

완전 Path Tracing은:

```txt
아직 무거움
```

.

---

# 그래도 실험은 가능

Three.js에서도:

```txt
PathTracingRenderer
```

실험 존재.

---

# Shader와 Raytracing 관계

Raytracing도 결국:

```txt
GPU Shader 기반 계산
```

입니다.

---

# SDF Raymarching과 차이

## Raymarching

```txt
거리 함수 기반
```

.

---

# Raytracing

```txt
실제 geometry 기반
```

.

---

# 둘 다 중요한 이유

미래 GPU 사고방식 이해 가능.

---

# AI와 Raytracing 관계

매우 중요 가능성 존재.

---

# 왜냐하면

AI는:

```txt
노이즈 제거
업스케일링
렌더 최적화
```

강함.

---

# 미래 가능성

```txt
AI Assisted Rendering
```

.

---

# 예시

```txt
AI shadow reconstruction
AI denoising
AI frame generation
```

.

---

# Frame Generation이란 무엇인가

```txt
AI가 중간 프레임 생성
```

입니다.

---

# 왜 혁신적인가

FPS 증가 가능.

---

# 결국 미래 렌더링 흐름

```txt
GPU
+
AI
+
Realtime Rendering
```

융합 가능성 큼.

---

# 당신에게 중요한 이유

현재 관심사:

```txt
AI
GPU
실시간 시각화
```

와 매우 잘 연결됨.

---

# 예시 가능성

```txt
AI 기반 실시간 금융 visualization
```

.

---

# 또는

```txt
에너지 시뮬레이션 rendering
```

.

---

# 왜 중요한가

미래 인터페이스는:

```txt
점점 더 실시간/고품질
```

가능성 존재.

---

# 하지만 가장 중요한 현실

지금 당장은:

```txt
R3F
Shader
GPU pipeline
```

기초가 더 중요.

---

# 왜냐하면

Raytracing도 결국:

```txt
GPU 기본 개념 위
```

에 존재.

---

# 실무 핵심 감각

좋은 그래픽 개발자는:

```txt
품질과 성능 균형
```

이해합니다.

---

# 결국 중요한 것

Raytracing은 단순 예쁜 효과가 아니라:

```txt
빛을 더 현실적으로 계산하는 기술
```

입니다.

---

# 이번 단계 핵심 정리

```txt
Raytracing = 빛 경로 추적 렌더링
Reflection/Refraction/GI 핵심
Path Tracing은 매우 현실적이지만 무거움
BVH는 Raytracing 최적화 핵심
Hybrid Rendering 많이 사용
AI Denoising 중요성 증가
미래는 AI + GPU + Rendering 융합 가능성 큼
현재는 Shader/GPU 기초가 가장 중요
