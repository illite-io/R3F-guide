# GPU 렌더링 파이프라인이란 무엇인가

이 단계에서는:

```txt
GPU가 실제로 어떻게 3D를 렌더링하는가
```

를 배웁니다.

---

# 왜 GPU 파이프라인이 중요한가

R3F/Three.js를 깊게 이해하려면:

```txt
GPU 내부 흐름
```

을 알아야 합니다.

---

# 이번 단계에서 배우는 것

```txt
Vertex Pipeline
Rasterization
Fragment Pipeline
Depth Buffer
Culling
Blending
Framebuffer
Render Target
```

---

# 가장 중요한 이해

3D 렌더링은 결국:

```txt
GPU 계산 흐름
```

입니다.

---

# 전체 GPU 렌더링 흐름

보통:

```txt
Vertex
→ Primitive Assembly
→ Rasterization
→ Fragment
→ Output
```

흐름.

---

# Vertex Stage란 무엇인가

첫 번째 GPU 단계.

---

# 역할

```txt
정점(vertex) 계산
```

입니다.

---

# Vertex란 무엇인가

```txt
3D 점 데이터
```

입니다.

---

# 예시

삼각형 하나는:

```txt
3개 vertex
```

필요.

---

# 왜 triangle 기반인가

GPU는:

```txt
삼각형 계산 최적화
```

되어 있기 때문.

---

# Vertex Shader 역할

```txt
정점 위치 계산
```

입니다.

---

# 예시

```glsl
gl_Position =
  projectionMatrix *
  modelViewMatrix *
  vec4(position,1.0);
```

---

# gl_Position이란 무엇인가

```txt
최종 vertex 위치
```

입니다.

---

# Matrix가 왜 중요한가

GPU는 결국:

```txt
행렬 기반 계산
```

하기 때문.

---

# Model Matrix란 무엇인가

```txt
객체 위치 변환
```

입니다.

---

# View Matrix란 무엇인가

```txt
카메라 시점 변환
```

입니다.

---

# Projection Matrix란 무엇인가

```txt
3D → 2D 투영 계산
```

입니다.

---

# 왜 필요한가

모니터는 결국:

```txt
2D 화면
```

이기 때문.

---

# Primitive Assembly란 무엇인가

```txt
vertex 연결 단계
```

입니다.

---

# 결과

```txt
triangle 생성
```

.

---

# Rasterization이란 무엇인가

매우 중요한 단계.

---

# 의미

```txt
triangle → 픽셀 변환
```

입니다.

---

# 왜 중요한가

GPU가 실제 화면 픽셀 계산 시작.

---

# Fragment란 무엇인가

```txt
픽셀 후보
```

입니다.

---

# Fragment Shader란 무엇인가

```txt
픽셀 색상 계산
```

입니다.

---

# 예시

```glsl
gl_FragColor =
  vec4(color,1.0);
```

---

# gl_FragColor 의미

```txt
최종 픽셀 색상
```

입니다.

---

# 왜 Fragment Shader가 비싼가

화면 전체 픽셀 계산 때문.

---

# 즉 중요한 것

```txt
화면 해상도 높을수록 비용 증가
```

.

---

# GPU 병렬 처리 핵심

GPU는:

```txt
수천 개 픽셀 동시 계산
```

가능.

---

# 그래서 Shader가 강력

```txt
대규모 병렬 처리
```

가능하기 때문.

---

# Depth Buffer란 무엇인가

매우 중요한 개념.

---

# 의미

```txt
깊이 저장 공간
```

입니다.

---

# 왜 필요한가

앞 물체가:

```txt
뒤 물체 가려야 함
```

.

---

# Depth Test란 무엇인가

```txt
더 가까운 픽셀만 출력
```

입니다.

---

# Transparent 문제

투명 객체는:

```txt
Depth 처리 어려움
```

존재.

---

# 왜냐하면

```txt
렌더링 순서 영향
```

있기 때문.

---

# 그래서 transparent가 비쌈

```txt
sorting 필요
```

.

---

# Backface Culling이란 무엇인가

매우 중요한 최적화.

---

# 의미

```txt
뒤집힌 면 제거
```

입니다.

---

# 왜 중요한가

안 보이는 면은:

```txt
렌더링 불필요
```

.

---

# GPU 최적화 핵심

```txt
안 보이는 것 제거
```

입니다.

---

# Frustum Culling 다시 이해

카메라 밖 객체 제거.

---

# 왜 중요한가

GPU 작업 감소 가능.

---

# Blending이란 무엇인가

```txt
색상 섞기
```

입니다.

---

# 어디에 사용하는가

```txt
Particle
Glow
Transparency
```

.

---

# Additive Blending이란 무엇인가

```txt
빛 더하기
```

입니다.

---

# 결과

```txt
겹칠수록 밝아짐
```

.

---

# 왜 Sci-Fi에 많이 사용하는가

```txt
에너지 느낌 강화
```

가능.

---

# Alpha Blending이란 무엇인가

```txt
투명도 기반 섞기
```

입니다.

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

# Instancing 중요한 이유

```txt
draw call 감소
```

가능.

---

# Framebuffer란 무엇인가

```txt
렌더 결과 저장 메모리
```

입니다.

---

# 쉽게 말하면

```txt
GPU 그림판
```

같은 개념.

---

# Render Target이란 무엇인가

```txt
렌더 결과 texture 저장
```

입니다.

---

# 왜 중요한가

후처리 핵심.

---

# Postprocessing 흐름

```txt
Scene Render
→ Texture 저장
→ Shader 후처리
```

.

---

# MRT란 무엇인가

```txt
Multiple Render Target
```

입니다.

---

# 의미

```txt
여러 texture 동시 출력
```

.

---

# 왜 중요한가

고급 렌더링 기술 핵심.

---

# Deferred Rendering이란 무엇인가

매우 중요한 렌더링 방식.

---

# 특징

```txt
Lighting 나중 계산
```

입니다.

---

# 장점

```txt
많은 light 처리 유리
```

.

---

# 단점

```txt
메모리 사용 증가
```

.

---

# Forward Rendering이란 무엇인가

기본 렌더링 방식.

---

# 특징

```txt
바로 lighting 계산
```

.

---

# Three.js 기본

보통:

```txt
Forward Rendering
```

기반.

---

# SSAO란 무엇인가

```txt
Ambient Occlusion 후처리
```

입니다.

---

# 왜 중요한가

```txt
입체감 증가
```

.

---

# Tone Mapping이란 무엇인가

```txt
HDR → 화면 색 변환
```

입니다.

---

# HDR이란 무엇인가

```txt
높은 밝기 범위
```

입니다.

---

# 왜 중요한가

현대 PBR 핵심.

---

# PBR 다시 이해

```txt
물리 기반 렌더링
```

입니다.

---

# GPU Memory란 무엇인가

```txt
GPU 전용 메모리
```

입니다.

---

# Texture가 위험한 이유

Texture는:

```txt
GPU 메모리 많이 사용
```

.

---

# Render Cost 주요 원인

보통:

```txt
draw call
fragment cost
texture
shadow
postprocessing
```

.

---

# Shadow 왜 비싼가

scene 추가 렌더링 필요.

---

# 왜 후처리 비싼가

fullscreen fragment 계산 때문.

---

# Fragment Cost란 무엇인가

```txt
픽셀당 계산량
```

입니다.

---

# 왜 모바일에서 위험한가

모바일 GPU는:

```txt
fragment 성능 약한 경우 많음
```

.

---

# Shader 최적화 핵심

```txt
불필요한 계산 제거
```

입니다.

---

# Loop 왜 위험한가

픽셀마다 반복 계산 발생 가능.

---

# Noise가 비싼 이유

수학 계산량 큼.

---

# GPU 친화적 사고란 무엇인가

```txt
병렬 처리 고려
```

입니다.

---

# CPU와 GPU 차이

CPU:

```txt
복잡한 논리 처리 강함
```

.

---

# GPU

```txt
대량 반복 계산 강함
```

.

---

# 그래서 중요한 것

```txt
GPU에 맞는 문제 전달
```

.

---

# WebGPU 시대 더 중요해지는 것

```txt
GPU Compute 이해
```

.

---

# Compute Shader란 무엇인가

```txt
GPU 일반 계산
```

입니다.

---

# 왜 혁신적인가

렌더링 외 계산도 GPU 가능.

---

# 예시

```txt
AI
Particle
Fluid
Physics
```

.

---

# R3F 개발자가 왜 알아야 하는가

고급 3D는 결국:

```txt
GPU 이해 수준
```

차이 큼.

---

# Shader 잘하는 사람 특징

```txt
GPU 흐름 이해
```

합니다.

---

# 실무에서 중요한 것

단순 효과보다:

```txt
왜 느린가 이해
```

중요.

---

# GPU 디버깅 도구

```txt
Spector.js
RenderDoc
Chrome GPU Tools
```

.

---

# Spector.js 중요한 이유

```txt
draw call
shader
texture
```

분석 가능.

---

# 결국 중요한 것

3D는 결국:

```txt
GPU와 대화하는 기술
```

입니다.

---

# 그리고 Shader란

```txt
GPU용 프로그램
```

입니다.

---

# R3F 이후 중요한 방향

```txt
Shader
GPU
WebGPU
Compute
```

입니다.

---

# 이번 단계 핵심 정리

```txt
GPU 렌더링은 pipeline 구조
Vertex Shader = 위치 계산
Fragment Shader = 픽셀 계산
Rasterization = triangle → pixel
Depth Buffer = 깊이 처리
Blending = 색상 혼합
Framebuffer = 렌더 결과 저장
draw call 최적화 매우 중요
GPU 이해가 고급 3D 핵심
