# Rendering Pipeline(렌더링 파이프라인)이란 무엇인가

이 단계에서는:

```txt
GPU가 실제로 어떻게
3D 데이터를 화면으로 만드는가
```

를 배웁니다.

---

# 왜 Rendering Pipeline이 중요한가

고급 그래픽 개발은 결국:

```txt
GPU 내부 흐름 이해
```

입니다.

---

# 대부분 개발자 수준

```txt
renderer.render() 호출
```

정도만 이해.

---

# 하지만 진짜 핵심

```txt
GPU 내부에서 무슨 일이 일어나는가
```

입니다.

---

# 이번 단계에서 배우는 것

```txt
Vertex Stage
Rasterization
Fragment Stage
Depth Test
Blending
Framebuffer
Pipeline State
```

---

# 가장 중요한 이해

GPU는 단순:

```txt
그림 그리는 장치
```

가 아닙니다.

---

# 실제로는

```txt
대량 병렬 계산 파이프라인
```

입니다.

---

# Rendering Pipeline이란 무엇인가

```txt
3D → 화면 변환 과정
```

입니다.

---

# 전체 흐름

```txt
Vertex Processing
→ Primitive Assembly
→ Rasterization
→ Fragment Processing
→ Output
```

.

---

# Vertex란 무엇인가

```txt
3D 점 데이터
```

입니다.

---

# 예시

genui{"math_block_widget_always_prefetch_v2":{"content":"(x,y,z)"}}

---

# Vertex Shader란 무엇인가

GPU 첫 번째 핵심 단계.

---

# 역할

```txt
vertex 위치 계산
```

입니다.

---

# 대표 작업

```txt
transform
animation
wave motion
```

.

---

# 핵심 공식

genui{"math_block_widget_always_prefetch_v2":{"content":"gl_Position=projectionMatrix\\times viewMatrix\\times modelMatrix\\times vec4(position,1.0)"}}

---

# 의미

```txt
3D 위치 → 화면 좌표 변환
```

.

---

# Model Matrix란 무엇인가

```txt
객체 transform
```

입니다.

---

# View Matrix란 무엇인가

```txt
카메라 기준 변환
```

입니다.

---

# Projection Matrix란 무엇인가

```txt
3D → 2D 투영
```

입니다.

---

# Primitive란 무엇인가

```txt
triangle 구성 단위
```

입니다.

---

# 왜 triangle 사용하는가

GPU가 triangle 처리 최적화됨.

---

# Primitive Assembly란 무엇인가

```txt
vertex → triangle 조립
```

입니다.

---

# Rasterization이란 무엇인가

매우 중요한 단계.

---

# 의미

```txt
triangle → pixel 변환
```

입니다.

---

# 즉 중요한 것

```txt
어떤 pixel이 triangle 안에 있는가 계산
```

.

---

# 결과

```txt
fragment 생성
```

.

---

# Fragment란 무엇인가

```txt
pixel 후보 데이터
```

입니다.

---

# Fragment Shader란 무엇인가

GPU 핵심 계산 단계.

---

# 역할

```txt
최종 색 계산
```

입니다.

---

# 대표 작업

```txt
lighting
texture
shadow
postprocessing
```

.

---

# fragment shader 예시

```glsl
gl_FragColor = vec4(1.0,0.0,0.0,1.0);
```

---

# 의미

```txt
빨간색 출력
```

.

---

# 왜 fragment shader가 비싼가

pixel 수가 매우 많기 때문.

---

# 4K 해상도 문제

```txt
수백만 pixel 계산
```

필요.

---

# 그래서 중요한 것

```txt
fragment 최적화
```

입니다.

---

# Texture Sampling이란 무엇인가

```txt
texture 데이터 읽기
```

입니다.

---

# 왜 비용 존재하는가

GPU memory access 필요.

---

# Varying이란 무엇인가

```txt
vertex → fragment 데이터 전달
```

입니다.

---

# 예시

```txt
uv
normal
color
```

.

---

# Interpolation이란 무엇인가

```txt
vertex 값 자동 보간
```

입니다.

---

# 왜 중요한가

부드러운 shading 가능.

---

# Depth Buffer란 무엇인가

매우 중요한 GPU 구조.

---

# 역할

```txt
가까운 물체 판별
```

입니다.

---

# 왜 필요한가

3D에서는:

```txt
앞뒤 관계 존재
```

.

---

# Depth Test란 무엇인가

```txt
더 가까운 pixel만 표시
```

입니다.

---

# Z-Fighting이란 무엇인가

```txt
깊이 충돌 현상
```

입니다.

---

# 왜 발생하는가

depth precision 한계.

---

# Blending이란 무엇인가

```txt
색 혼합
```

입니다.

---

# 대표 예시

```txt
투명 효과
particle
glow
```

.

---

# Transparent가 어려운 이유

```txt
렌더 순서 중요
```

.

---

# Overdraw란 무엇인가

```txt
같은 pixel 여러 번 계산
```

입니다.

---

# 왜 위험한가

fragment 비용 증가.

---

# Framebuffer란 무엇인가

```txt
렌더 결과 저장 공간
```

입니다.

---

# Postprocessing 구조

보통:

```txt
scene render
→ framebuffer 저장
→ effect 적용
```

.

---

# Render Pass란 무엇인가

```txt
한 번의 렌더 단계
```

입니다.

---

# Deferred Rendering이란 무엇인가

고급 렌더링 방식.

---

# 특징

```txt
geometry 정보 먼저 저장
```

.

---

# 장점

```txt
많은 light 처리 가능
```

.

---

# 하지만 문제

```txt
메모리 비용 증가
```

.

---

# Forward Rendering이란 무엇인가

기본적인 렌더링 방식.

---

# 특징

```txt
바로 lighting 계산
```

.

---

# 왜 웹에서 많이 사용하는가

구조 단순.

---

# State Change란 무엇인가

```txt
GPU 설정 변경
```

입니다.

---

# 예시

```txt
shader 변경
texture 변경
blend 변경
```

.

---

# 왜 중요한가

GPU pipeline flush 가능.

---

# Draw Call이란 무엇인가

```txt
GPU 렌더 요청
```

입니다.

---

# 왜 drawcall 줄이는가

CPU/GPU overhead 감소.

---

# Instancing 중요한 이유

```txt
drawcall 감소 가능
```

.

---

# GPU Pipeline 핵심 감각

```txt
데이터 흐름 이해
```

입니다.

---

# 즉 중요한 것

```txt
vertex
→ fragment
→ framebuffer
```

흐름.

---

# Raytracing과 차이

Rasterization은:

```txt
triangle 기반
```

.

---

# Raytracing은

```txt
광선 기반
```

.

---

# 하지만 둘 다 결국

```txt
GPU pipeline
```

입니다.

---

# WebGPU 시대 변화 가능성

점점:

```txt
더 낮은 수준 GPU 제어 가능
```

.

---

# 그래서 중요한 것

```txt
렌더링 원리 이해
```

입니다.

---

# 당신에게 특히 중요한 이유

현재 관심사:

```txt
Realtime Visualization
GPU
Shader
```

.

---

# 모두 연결 가능

```txt
렌더링 pipeline 이해
```

와 직접 연결.

---

# 실무 핵심 감각

좋은 그래픽 개발자는:

```txt
왜 느린지 pipeline 관점 이해
```

합니다.

---

# 그리고 마지막 핵심

Rendering은 단순 그림 출력이 아니라:

```txt
GPU 기반 대량 병렬 계산 시스템
```

입니다.

---

# 이번 단계 핵심 정리

```txt
Rendering Pipeline은 3D → 화면 변환 과정
Vertex Shader는 위치 계산
Rasterization은 triangle → pixel 변환
Fragment Shader는 최종 색 계산
Depth Buffer는 앞뒤 판별
Transparent는 렌더 순서 중요
Framebuffer/Postprocessing 비용 큼
좋은 최적화는 pipeline 흐름 이해
