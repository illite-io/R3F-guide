# WebGL 내부 동작이란 무엇인가

이 단계에서는:

```txt
Three.js와 R3F 아래에서
실제로 동작하는 WebGL 구조
```

를 배웁니다.

---

# 왜 WebGL 이해가 중요한가

R3F는 결국:

```txt
Three.js wrapper
```

입니다.

그리고 Three.js는 결국:

```txt
WebGL wrapper
```

입니다.

---

# 즉 핵심

```txt
고급 3D 이해
=
WebGL 이해
```

입니다.

---

# 이번 단계에서 배우는 것

```txt
WebGL Context
Buffer
Attribute
Uniform
Texture Unit
VAO
VBO
EBO
State Machine
```

---

# 가장 중요한 이해

WebGL은:

```txt
브라우저 GPU 접근 API
```

입니다.

---

# 쉽게 말하면

```txt
JavaScript로 GPU 제어
```

하는 기술.

---

# WebGL 기반 구조

실제 흐름:

```txt
R3F
→ Three.js
→ WebGL API
→ GPU Driver
→ GPU
```

.

---

# WebGL Context란 무엇인가

가장 먼저 생성되는 것.

---

# 의미

```txt
GPU 연결 객체
```

입니다.

---

# 예시

```js
const gl =
  canvas.getContext("webgl2");
```

---

# gl이란 무엇인가

```txt
GPU 제어 객체
```

입니다.

---

# 왜 중요한가

모든 GPU 명령은:

```txt
gl.xxx()
```

형태로 전달.

---

# WebGL은 상태 머신(State Machine)

매우 중요한 개념.

---

# 의미

```txt
현재 GPU 상태 저장 구조
```

입니다.

---

# 왜 중요한가

WebGL은 보통:

```txt
현재 상태 변경
→ draw
```

패턴 사용.

---

# 예시

```js
gl.bindBuffer(...)
gl.useProgram(...)
gl.drawArrays(...)
```

---

# Buffer란 무엇인가

```txt
GPU 메모리 공간
```

입니다.

---

# 왜 필요한가

vertex 데이터는:

```txt
GPU 메모리에 저장
```

되어야 하기 때문.

---

# VBO란 무엇인가

```txt
Vertex Buffer Object
```

입니다.

---

# 역할

```txt
vertex 데이터 저장
```

.

---

# 예시

```js
const buffer =
  gl.createBuffer();
```

---

# 그리고 연결

```js
gl.bindBuffer(
  gl.ARRAY_BUFFER,
  buffer
);
```

---

# 왜 bind가 중요한가

현재 사용할 buffer 지정.

---

# BufferData란 무엇인가

```txt
GPU에 실제 데이터 업로드
```

입니다.

---

# 예시

```js
gl.bufferData(
  gl.ARRAY_BUFFER,
  vertices,
  gl.STATIC_DRAW
);
```

---

# STATIC_DRAW란 무엇인가

```txt
자주 변경 안 되는 데이터
```

입니다.

---

# Attribute란 무엇인가

매우 중요한 개념.

---

# 의미

```txt
vertex별 데이터
```

입니다.

---

# 예시

```txt
position
normal
uv
color
```

.

---

# position attribute 예시

```glsl
attribute vec3 position;
```

---

# 왜 중요한가

vertex shader 입력값.

---

# Vertex Shader 흐름

```txt
attribute 입력
→ 계산
→ gl_Position 출력
```

.

---

# Uniform이란 무엇인가

```txt
모든 vertex/pixel 공통 데이터
```

입니다.

---

# 예시

```txt
time
resolution
camera
light
```

.

---

# Uniform 예시

```glsl
uniform float uTime;
```

---

# 왜 중요한가

CPU → GPU 데이터 전달 핵심.

---

# Attribute vs Uniform 차이

## Attribute

```txt
vertex마다 다름
```

---

# Uniform

```txt
전체 공통
```

.

---

# Varying이란 무엇인가

```txt
Vertex → Fragment 전달 데이터
```

입니다.

---

# 예시

```glsl
varying vec2 vUv;
```

---

# 왜 필요한가

fragment shader는:

```txt
vertex 정보 일부 필요
```

하기 때문.

---

# Shader Program이란 무엇인가

```txt
Vertex + Fragment Shader 조합
```

입니다.

---

# 예시

```js
const program =
  gl.createProgram();
```

---

# 그리고 연결

```js
gl.attachShader(...)
```

.

---

# Compile 과정

Shader는:

```txt
GPU용 코드 컴파일
```

됩니다.

---

# Shader Compile Error란 무엇인가

Shader 코드 문법 오류.

---

# 왜 디버깅 어려운가

GPU 내부 오류라:

```txt
메시지 불친절
```

한 경우 많음.

---

# Texture란 무엇인가

```txt
GPU 이미지 데이터
```

입니다.

---

# Texture Unit이란 무엇인가

```txt
GPU texture 슬롯
```

입니다.

---

# 왜 필요한가

Shader가:

```txt
여러 texture 동시 사용 가능
```

하기 때문.

---

# Texture Sample이란 무엇인가

```txt
texture 색상 읽기
```

입니다.

---

# 예시

```glsl
vec4 tex =
  texture2D(map, uv);
```

---

# UV 다시 이해

```txt
texture 좌표
```

입니다.

범위:

```txt
0~1
```

.

---

# VAO란 무엇인가

```txt
Vertex Array Object
```

입니다.

---

# 역할

```txt
attribute 상태 저장
```

.

---

# 왜 중요한가

매번 attribute 설정 비용 감소.

---

# EBO란 무엇인가

```txt
Element Buffer Object
```

입니다.

---

# 역할

```txt
index 데이터 저장
```

.

---

# 왜 index 사용하는가

vertex 재사용 가능.

---

# 예시

정점 공유 가능:

```txt
메모리 절약
```

.

---

# DrawArrays란 무엇인가

```txt
순차 vertex 렌더링
```

입니다.

---

# DrawElements란 무엇인가

```txt
index 기반 렌더링
```

입니다.

---

# 왜 DrawElements 많이 사용하는가

vertex 재사용 가능.

---

# WebGL 상태 변경 비용

매우 중요한 성능 개념.

---

# 예시

```txt
shader 변경
texture 변경
blend mode 변경
```

.

---

# 왜 위험한가

GPU pipeline flush 가능.

---

# 그래서 중요한 것

```txt
상태 변경 최소화
```

.

---

# Material이 draw call 증가 이유

material 변경 시:

```txt
GPU 상태 변경
```

발생.

---

# Instancing 다시 중요한 이유

```txt
draw call 감소
```

가능.

---

# Framebuffer란 무엇인가

```txt
렌더 결과 저장 공간
```

입니다.

---

# 왜 중요한가

후처리 핵심.

---

# Render Target 다시 이해

```txt
렌더 결과를 texture로 저장
```

입니다.

---

# Postprocessing 흐름

```txt
Scene Render
→ Texture 저장
→ Fullscreen Shader
```

.

---

# Fullscreen Quad란 무엇인가

```txt
화면 전체 rectangle
```

입니다.

---

# 왜 사용하는가

후처리 shader 적용.

---

# WebGL1 vs WebGL2 차이

WebGL2는:

```txt
더 현대 GPU 기능 지원
```

합니다.

---

# 예시

```txt
VAO
MRT
Instancing 강화
```

.

---

# Three.js는 보통 WebGL2 우선 사용

가능하면:

```txt
WebGL2 사용
```

합니다.

---

# GPU Driver란 무엇인가

```txt
브라우저와 GPU 사이 번역기
```

입니다.

---

# 왜 플랫폼별 차이 생기는가

GPU Driver 구현 차이 때문.

---

# Shader가 기기마다 다를 수 있는 이유

```txt
GPU vendor 차이
```

존재.

---

# 예시 GPU 회사

```txt
NVIDIA
AMD
Intel
Apple
Qualcomm
```

.

---

# 모바일 GPU 특징

```txt
전력 제한
```

매우 중요.

---

# 그래서 모바일 최적화 중요

```txt
fragment 비용 감소
```

핵심.

---

# Tile Based Rendering이란 무엇인가

모바일 GPU 특징 중 하나.

---

# 의미

```txt
화면을 타일 단위 처리
```

.

---

# 왜 중요한가

모바일 최적화 전략 영향.

---

# WebGL Debugging 도구

```txt
Spector.js
Chrome DevTools
```

.

---

# Spector.js 역할

```txt
draw call 분석
shader 분석
texture 분석
```

.

---

# 실무에서 중요한 것

```txt
왜 느린지 이해
```

입니다.

---

# GPU 개발자 사고방식

```txt
병렬 처리 친화적 설계
```

입니다.

---

# CPU 사고와 차이

CPU:

```txt
복잡한 논리 처리
```

강함.

---

# GPU

```txt
대량 반복 계산
```

강함.

---

# 그래서 Shader 핵심

```txt
같은 계산 대량 수행
```

입니다.

---

# WebGPU 시대 변화

앞으로는:

```txt
GPU 직접 제어 강화
```

가능성 큼.

---

# 하지만 중요한 것

WebGL 기초 이해는 여전히 중요.

---

# 왜냐하면

GPU 렌더링 핵심 개념은:

```txt
계속 유지
```

되기 때문.

---

# 결국 중요한 것

R3F 고급 실력은:

```txt
GPU 구조 이해 수준
```

차이 큼.

---

# 이번 단계 핵심 정리

```txt
WebGL = 브라우저 GPU API
gl context = GPU 연결 객체
Buffer = GPU 메모리
Attribute = vertex 데이터
Uniform = 공통 데이터
Texture = GPU 이미지 데이터
Framebuffer = 렌더 결과 저장
WebGL은 state machine 구조
GPU 이해가 고급 3D 핵심
