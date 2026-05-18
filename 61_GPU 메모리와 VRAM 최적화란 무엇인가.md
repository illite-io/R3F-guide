# GPU 메모리와 VRAM 최적화란 무엇인가

이 단계에서는:

```txt
왜 고급 그래픽 개발에서는
GPU 메모리(VRAM) 이해가 중요한가
```

를 배웁니다.

---

# 왜 VRAM이 중요한가

많은 개발자는:

```txt
FPS만 성능이라고 생각
```

합니다.

---

# 하지만 실제 중요한 것

```txt
메모리 사용량
```

입니다.

---

# 왜냐하면

VRAM 부족 시:

```txt
심각한 성능 저하
```

발생 가능.

---

# 이번 단계에서 배우는 것

```txt
VRAM
Texture Memory
Buffer Memory
Bandwidth
MipMap
Compression
Streaming
LOD
```

---

# 가장 중요한 이해

GPU는:

```txt
자기 전용 메모리 사용
```

합니다.

---

# 이것을 보통

```txt
VRAM(Video RAM)
```

이라고 부릅니다.

---

# 왜 중요한가

GPU 계산 데이터 대부분이:

```txt
VRAM에 존재
```

하기 때문.

---

# 대표 VRAM 사용 요소

```txt
Texture
Geometry
Framebuffer
Shadow Map
Postprocessing Buffer
```

.

---

# 실제로 가장 무거운 것

보통:

```txt
Texture
```

입니다.

---

# 왜 Texture가 위험한가

고해상도 texture는:

```txt
엄청난 메모리 사용
```

가능.

---

# 예시

## 4K Texture

```txt
4096 x 4096
```

.

---

# 왜 위험한가

픽셀 수가 매우 많기 때문.

---

# Texture 메모리 대략 계산

RGBA 기준:

genui{"math_block_widget_always_prefetch_v2":{"content":"4096\\times4096\\times4"}}

---

# 의미

```txt
약 64MB 이상 가능
```

.

---

# 그런데 현실 문제

보통 texture 여러 장 사용.

---

# 예시

```txt
baseColor
normal
roughness
metalness
AO
emissive
```

.

---

# 결과

```txt
VRAM 급증
```

.

---

# 그래서 중요한 것

```txt
Texture Compression
```

입니다.

---

# KTX2란 무엇인가

웹에서 매우 중요한 texture 압축 방식.

---

# 왜 중요한가

```txt
VRAM 사용량 감소
```

가능.

---

# 그리고 추가 장점

```txt
다운로드 용량 감소
```

가능.

---

# MipMap이란 무엇인가

매우 중요한 texture 기술.

---

# 의미

```txt
작은 texture 버전들
```

입니다.

---

# 왜 필요한가

멀리 있는 texture는:

```txt
굳이 고해상도 필요 없음
```

.

---

# Mipmap 장점

```txt
성능 향상
aliasing 감소
```

.

---

# Geometry도 VRAM 사용

왜냐하면:

```txt
vertex 데이터 저장 필요
```

.

---

# Polygon 많은 모델 문제

```txt
vertex memory 증가
```

.

---

# 그래서 중요한 것

```txt
LOD(Level Of Detail)
```

입니다.

---

# LOD란 무엇인가

```txt
거리 따라 모델 단순화
```

입니다.

---

# 가까이

```txt
고해상도 모델
```

.

---

# 멀리

```txt
저해상도 모델
```

.

---

# 왜 중요한가

```txt
VRAM + GPU 계산 절약
```

가능.

---

# Instancing도 중요

```txt
같은 mesh 반복 재사용
```

가능.

---

# 왜 VRAM 절약 가능한가

geometry 중복 저장 감소.

---

# Framebuffer란 무엇인가

```txt
렌더링 결과 저장 메모리
```

입니다.

---

# Postprocessing이 비싼 이유

추가 framebuffer 필요.

---

# 예시

```txt
Bloom
SSAO
Depth Effect
Motion Blur
```

.

---

# ShadowMap도 VRAM 사용

왜냐하면:

```txt
depth texture 저장
```

필요.

---

# Shadow 품질 높이면

```txt
메모리 증가
```

.

---

# Render Target이란 무엇인가

```txt
중간 렌더링 버퍼
```

입니다.

---

# 왜 중요한가

현대 렌더링 대부분:

```txt
다중 pass 구조
```

.

---

# Bandwidth란 무엇인가

```txt
GPU 메모리 전송량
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

# 즉 성능 핵심 중 하나

```txt
메모리 접근 최적화
```

입니다.

---

# Texture Streaming이란 무엇인가

```txt
필요한 texture만 로딩
```

입니다.

---

# 왜 중요한가

오픈월드/대형 프로젝트에서 필수 수준.

---

# Virtual Texture란 무엇인가

```txt
필요한 부분만 메모리 사용
```

입니다.

---

# Unreal Nanite와 연결 가능

현대 엔진 핵심 방향 중 하나.

---

# GPU Crash 원인 중 하나

```txt
VRAM 부족
```

입니다.

---

# 대표 증상

```txt
frame drop
texture 깨짐
브라우저 crash
```

.

---

# 모바일에서 특히 중요

모바일 GPU는:

```txt
VRAM 제한 큼
```

.

---

# 그래서 모바일 전략 중요

```txt
texture 크기 제한
```

필수.

---

# 실무 추천

```txt
2K 이하 texture 우선
```

.

---

# 대부분 경우

4K는 과할 수 있음.

---

# 압축 format 중요

예시:

```txt
Basis
KTX2
ASTC
BC7
```

.

---

# GPU Friendly Asset 핵심

```txt
작고 효율적인 데이터
```

입니다.

---

# 좋은 실무 감각

```txt
안 보이는 디테일 제거
```

입니다.

---

# 왜냐하면

사용자는 보통:

```txt
전체 경험 인식
```

하지 pixel 단위 인식 아님.

---

# VRAM 디버깅 방법

대표 도구:

```txt
Chrome DevTools
Spector.js
GPU Profiler
```

.

---

# 확인 가능한 것

```txt
texture memory
drawcall
framebuffer
```

.

---

# AI 시대에도 중요 가능성

왜냐하면:

```txt
실시간 데이터 증가
```

가능성 있기 때문.

---

# 즉 미래 핵심 중 하나

```txt
효율적인 GPU 메모리 관리
```

입니다.

---

# 당신에게 특히 중요한 이유

현재 관심사:

```txt
Realtime Visualization
GPU
AI
```

.

---

# 모두 연결 가능

```txt
대량 데이터 GPU 처리
```

.

---

# 예시 가능성

```txt
실시간 금융 particle visualization
```

.

---

# 또는

```txt
에너지 digital twin
```

.

---

# 왜 중요한가

```txt
데이터 많아질수록 VRAM 중요
```

.

---

# 실무 핵심 감각

좋은 그래픽 개발자는:

```txt
보이는 것보다
안 보이는 비용 이해
```

합니다.

---

# 그리고 마지막 핵심

GPU 최적화는 단순 FPS가 아니라:

```txt
메모리 흐름 최적화
```

에 가깝습니다.

---

# 이번 단계 핵심 정리

```txt
VRAM은 GPU 전용 메모리
Texture가 가장 무거운 경우 많음
KTX2/Mipmap 매우 중요
LOD와 Instancing 중요
Framebuffer/Postprocessing 비용 큼
Texture Streaming 중요
모바일은 VRAM 제한 큼
좋은 최적화는 메모리 흐름 이해
