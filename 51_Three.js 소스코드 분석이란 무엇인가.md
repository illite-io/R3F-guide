# Three.js 소스코드 분석이란 무엇인가

이 단계에서는:

```txt
Three.js 내부가 실제로 어떻게 동작하는지
소스코드 관점에서 이해
```

를 배웁니다.

---

# 왜 소스코드 분석이 중요한가

진짜 실력 차이는 결국:

```txt
라이브러리 내부 이해 수준
```

에서 발생합니다.

---

# 대부분 개발자 수준

```txt
사용만 가능
```

.

---

# 하지만 고급 개발자 차이

```txt
왜 그렇게 동작하는지 이해
```

합니다.

---

# 이번 단계에서 배우는 것

```txt
Renderer 구조
Scene Graph 내부
Material 시스템
Shader Pipeline
Geometry 구조
Render Loop
WebGLRenderer
```

---

# 가장 중요한 이해

Three.js는 결국:

```txt
WebGL 추상화 엔진
```

입니다.

---

# 즉 핵심

Three.js 역할은:

```txt
복잡한 WebGL을 쉽게 사용 가능하게 만듦
```

.

---

# Renderer란 무엇인가

Three.js 핵심 엔진.

---

# 대표 클래스

```txt
WebGLRenderer
```

.

---

# 역할

```txt
Scene → GPU 렌더링
```

입니다.

---

# 실제 흐름

```txt
Scene
→ Camera
→ Render List 생성
→ Shader 준비
→ Draw Call 실행
```

.

---

# render 함수 핵심

보통:

```js
renderer.render(scene, camera);
```

.

---

# 내부에서는 무엇을 하는가

실제로는 매우 많은 작업 수행.

---

# 예시

```txt
visible object 수집
sort
shader 준비
uniform 전달
draw call
```

.

---

# Scene Graph 내부 구조

Three.js는:

```txt
Object3D tree 구조
```

입니다.

---

# 모든 객체 공통 부모

```txt
Object3D
```

.

---

# Mesh도 Object3D

```txt
position
rotation
scale
```

공유.

---

# updateMatrixWorld란 무엇인가

매우 중요한 내부 함수.

---

# 역할

```txt
부모 transform 포함 최종 계산
```

입니다.

---

# 왜 중요한가

Scene Graph 핵심 동작.

---

# Camera도 Object3D

즉:

```txt
카메라도 transform 계산
```

.

---

# Frustum Culling 내부 동작

렌더 전:

```txt
카메라 안 보이는 객체 제거
```

.

---

# 왜 중요한가

GPU 비용 감소.

---

# Geometry란 무엇인가

```txt
vertex 데이터 저장 구조
```

입니다.

---

# BufferGeometry 중요한 이유

현대 Three.js 핵심 geometry 구조.

---

# 내부 저장 방식

```txt
TypedArray 기반
```

입니다.

---

# 왜 TypedArray 사용하는가

GPU 업로드 효율 때문.

---

# position attribute 예시

```js
geometry.attributes.position
```

.

---

# attribute란 무엇인가

```txt
vertex 데이터 묶음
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

# Material 시스템이란 무엇인가

```txt
Shader 설정 래퍼
```

에 가까움.

---

# 예시

```txt
MeshStandardMaterial
MeshPhysicalMaterial
ShaderMaterial
```

.

---

# MeshStandardMaterial 내부

실제로는:

```txt
PBR shader 구성
```

.

---

# 왜 복잡한가

조명 계산 매우 많음.

---

# ShaderChunk란 무엇인가

매우 중요한 내부 구조.

---

# 의미

```txt
shader 코드 조각
```

입니다.

---

# 왜 사용하는가

shader 재사용 가능.

---

# 예시

```txt
fog
light
shadow
toneMapping
```

등.

---

# Shader compile 과정

Three.js는:

```txt
material 기반 shader 생성
```

합니다.

---

# 즉 중요한 것

shader가 항상 고정 아님.

---

# Material 옵션에 따라

```txt
shader 코드 자동 변경
```

가능.

---

# Uniform 관리도 내부 처리

예시:

```txt
light
camera
fog
tone mapping
```

자동 전달.

---

# WebGLProgram이란 무엇인가

```txt
GPU shader program
```

입니다.

---

# Renderer 내부 핵심 작업

```txt
shader compile/cache 관리
```

.

---

# 왜 cache 중요한가

shader compile 매우 비쌈.

---

# Render List란 무엇인가

```txt
현재 frame 렌더 객체 목록
```

입니다.

---

# 왜 sorting 하는가

```txt
transparent 처리
state change 최소화
```

.

---

# Transparent sorting 문제

매우 유명한 그래픽 문제.

---

# 이유

```txt
depth 처리 어려움
```

.

---

# Opaque vs Transparent 차이

## Opaque

```txt
depth write 가능
```

.

---

# Transparent

```txt
렌더 순서 중요
```

.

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

# 왜 비용 존재하는가

GPU pipeline flush 가능.

---

# Renderer 최적화 핵심

```txt
state change 최소화
```

.

---

# Texture 내부 구조

Three.js texture는 결국:

```txt
GPU texture wrapper
```

.

---

# uploadTexture란 무엇인가

```txt
GPU texture 업로드
```

입니다.

---

# 왜 texture 무거운가

GPU 메모리 사용량 큼.

---

# ShadowMap 내부 동작

매우 중요한 렌더링 구조.

---

# 실제 흐름

```txt
Light 기준 scene 렌더
→ depth 저장
→ 그림자 계산
```

.

---

# 왜 shadow 비싼가

scene 추가 렌더링 필요.

---

# EffectComposer 내부 구조

후처리 파이프라인.

---

# 흐름

```txt
RenderPass
→ EffectPass
→ Screen Output
```

.

---

# 왜 후처리 비싼가

fullscreen fragment shader 때문.

---

# AnimationMixer란 무엇인가

```txt
애니메이션 관리 시스템
```

입니다.

---

# 내부 역할

```txt
clip update
bone update
weight blending
```

.

---

# Skeleton 구조란 무엇인가

```txt
bone hierarchy
```

입니다.

---

# 왜 GPU skinning 중요한가

CPU보다:

```txt
애니메이션 계산 빠름
```

.

---

# Instancing 내부 구조

```txt
하나 mesh
+
instance matrix array
```

.

---

# 왜 drawcall 감소 가능한가

GPU가:

```txt
같은 mesh 반복 처리
```

가능.

---

# Render Loop 내부

Three.js는 보통:

```js
requestAnimationFrame
```

기반.

---

# R3F useFrame 의미

```txt
Three.js render loop hook
```

에 가까움.

---

# Clock 클래스란 무엇인가

```txt
delta time 계산
```

입니다.

---

# 왜 delta time 중요한가

FPS 달라도:

```txt
일관된 움직임 가능
```

.

---

# WebGLRenderer 내부 핵심 철학

```txt
WebGL 복잡성 숨기기
```

입니다.

---

# 하지만 결국 중요한 것

내부는 여전히:

```txt
GPU pipeline
```

입니다.

---

# 소스코드 읽는 추천 순서

## 1

```txt
Object3D
```

.

---

# 2

```txt
WebGLRenderer
```

.

---

# 3

```txt
BufferGeometry
```

.

---

# 4

```txt
Material
```

.

---

# 5

```txt
ShaderChunk
```

.

---

# 왜 중요한가

고급 문제 해결 능력 증가.

---

# 실무에서 큰 차이

소스 이해 가능한 사람은:

```txt
커스터마이징 가능
```

.

---

# 예시

```txt
custom renderer
custom material
custom pipeline
```

.

---

# WebGPU 시대에도 중요한 이유

핵심 개념은:

```txt
계속 유지
```

되기 때문.

---

# 결국 중요한 것

Three.js를 깊게 이해한다는 것은:

```txt
GPU 렌더링 구조 이해
```

에 가까움.

---

# 그리고 마지막 핵심

좋은 엔지니어 특징:

```txt
라이브러리 뒤 원리 이해
```

입니다.

---

# 이번 단계 핵심 정리

```txt
Three.js는 WebGL 추상화 엔진
WebGLRenderer가 핵심
Object3D는 scene graph 기반
BufferGeometry는 TypedArray 사용
Material은 shader 래퍼에 가까움
Renderer는 sorting/state 관리 수행
Shadow/Postprocessing은 비용 큼
소스코드 이해는 고급 실력 차이
