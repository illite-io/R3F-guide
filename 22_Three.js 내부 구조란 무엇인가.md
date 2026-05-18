# Three.js 내부 구조란 무엇인가

R3F를 제대로 마스터하려면:

```txt
Three.js 내부 구조
```

를 이해해야 합니다.

왜냐하면:

```txt
R3F는 결국 Three.js 래퍼(wrapper)
```

이기 때문입니다.

---

# 가장 중요한 이해

R3F는:

```txt
Three.js를 React 방식으로 사용하게 해주는 라이브러리
```

입니다.

즉:

```txt
실제 렌더링 엔진은 Three.js
```

입니다.

---

# 이번 단계에서 배우는 것

```txt
Scene Graph
Renderer
Camera
Object3D
Mesh
Material
Geometry
Render Loop
GPU Pipeline
Matrix
```

---

# Three.js 핵심 구조

Three.js는 크게:

```txt
Scene
Camera
Renderer
```

3개가 핵심입니다.

---

# Scene이란 무엇인가

```txt
3D 세계 전체
```

입니다.

쉽게 말하면:

```txt
무대
```

입니다.

---

# Scene 안에 들어가는 것

```txt
mesh
light
camera
group
particle
```

등.

---

# Camera란 무엇인가

```txt
무대를 바라보는 눈
```

입니다.

---

# Renderer란 무엇인가

```txt
실제 GPU 렌더링 수행
```

입니다.

---

# 즉 전체 흐름

```txt
Scene
→ Camera
→ Renderer
→ 화면 출력
```

입니다.

---

# Three.js 기본 코드

```js
const scene =
  new THREE.Scene();

const camera =
  new THREE.PerspectiveCamera();

const renderer =
  new THREE.WebGLRenderer();
```

---

# 그리고 렌더링

```js
renderer.render(scene, camera);
```

---

# R3F가 하는 일

R3F는 이 복잡한 구조를:

```txt
React 컴포넌트화
```

합니다.

---

# 예시 비교

## Three.js 원본

```js
const mesh =
  new THREE.Mesh(
    geometry,
    material
  );

scene.add(mesh);
```

---

# R3F 방식

```jsx
<mesh>
  <boxGeometry />
  <meshStandardMaterial />
</mesh>
```

---

# 왜 혁신적이었는가

Three.js는 원래:

```txt
명령형(imperative)
```

입니다.

R3F는:

```txt
선언형(declarative)
```

으로 변경.

---

# 선언형이란 무엇인가

```txt
무엇을 만들지 선언
```

입니다.

---

# 명령형이란 무엇인가

```txt
어떻게 만들지 직접 작성
```

입니다.

---

# React 개발자에게 중요한 이유

즉:

```txt
React 사고방식으로
3D 개발 가능
```

해짐.

---

# Object3D란 무엇인가

매우 중요한 Three.js 핵심 클래스.

---

# 의미

```txt
3D 객체 기본 부모 클래스
```

입니다.

---

# 대부분 상속 구조

```txt
Mesh
Group
Camera
Light
```

모두 내부적으로:

```txt
Object3D 상속
```

합니다.

---

# Object3D 핵심 속성

```txt
position
rotation
scale
matrix
children
parent
```

---

# 왜 중요한가

Three.js는 결국:

```txt
Object3D 트리 구조
```

입니다.

---

# Scene Graph 다시 이해

```txt
Scene
 └ Group
    └ Mesh
```

같은 구조.

---

# Matrix란 무엇인가

매우 중요한 3D 수학 개념.

---

# Matrix 의미

```txt
3D 변환 계산 데이터
```

입니다.

---

# position/rotation/scale 관계

Three.js 내부적으로는 결국:

```txt
Matrix 계산
```

으로 변환됩니다.

---

# 왜 Matrix가 중요한가

GPU는:

```txt
Matrix 기반 계산
```

하기 때문입니다.

---

# Mesh란 무엇인가

```txt
Geometry + Material
```

조합 객체.

---

# Geometry 역할

```txt
모양 데이터
```

---

# Material 역할

```txt
표면 데이터
```

---

# Renderer 내부 구조

Renderer는 내부적으로:

```txt
GPU 명령 생성
```

합니다.

---

# 실제 GPU 흐름

```txt
Scene 분석
→ Matrix 계산
→ Shader 실행
→ GPU Draw Call
→ 화면 출력
```

---

# Render Loop란 무엇인가

```txt
매 프레임 렌더링 반복
```

입니다.

---

# 내부적으로는

```txt
requestAnimationFrame
```

기반.

---

# R3F useFrame 관계

```jsx
useFrame(() => {})
```

는 결국:

```txt
Three.js render loop 연결
```

입니다.

---

# GPU Pipeline이란 무엇인가

GPU 내부 렌더링 흐름.

---

# 대략적인 흐름

```txt
Vertex Shader
→ Rasterization
→ Fragment Shader
→ Final Image
```

---

# Vertex Shader 역할

```txt
vertex 위치 계산
```

---

# Fragment Shader 역할

```txt
픽셀 색상 계산
```

---

# Rasterization이란 무엇인가

```txt
삼각형 → 픽셀 변환
```

입니다.

---

# 왜 triangle 기반인가

GPU는:

```txt
triangle 계산 최적화
```

되어 있기 때문.

---

# Depth Buffer란 무엇인가

```txt
앞뒤 깊이 저장
```

입니다.

---

# 왜 중요한가

앞에 있는 물체가:

```txt
뒤 물체 가려야 함
```

니다.

---

# Z-Fighting이란 무엇인가

매우 가까운 surface끼리:

```txt
깜빡임 발생
```

현상.

---

# 왜 발생하는가

Depth precision 문제.

---

# Frustum이란 무엇인가

카메라가 보는:

```txt
피라미드 영역
```

입니다.

---

# Frustum Culling

카메라 밖 객체 제거.

---

# Draw Call 다시 이해

GPU 렌더 요청 횟수.

실무 성능 핵심.

---

# Material이 draw call에 영향

Material 변경 시:

```txt
GPU 상태 변경
```

발생.

즉:

```txt
draw call 증가 가능
```

.

---

# Texture도 GPU 리소스

Texture는:

```txt
GPU 메모리 사용
```

합니다.

---

# ShaderMaterial 내부 구조

ShaderMaterial은:

```txt
직접 GPU shader 작성
```

가능.

---

# Uniform 다시 이해

```txt
CPU → GPU 데이터 전달
```

입니다.

---

# Attribute란 무엇인가

```txt
vertex별 데이터
```

입니다.

예시:

```txt
position
normal
uv
color
```

---

# Varying 다시 이해

```txt
Vertex → Fragment 전달 데이터
```

입니다.

---

# WebGLRenderer 내부 동작

Three.js는 내부적으로:

```txt
WebGL API 호출
```

합니다.

---

# 실제로는

```js
gl.drawElements(...)
```

같은 GPU 호출 수행.

---

# R3F reconciler란 무엇인가

매우 중요한 개념.

---

# 의미

```txt
React Virtual DOM
→ Three.js 객체 동기화
```

시스템.

---

# 왜 혁신적인가

React state 변경 시:

```txt
자동으로 Three.js 객체 업데이트
```

가능.

---

# Fiber란 무엇인가

React 내부 렌더링 엔진 이름.

R3F 이름도 여기서 옴.

---

# React Fiber와 관계

R3F는:

```txt
React Fiber 기반 custom renderer
```

입니다.

---

# custom renderer란 무엇인가

React는 원래:

```txt
HTML 렌더링
```

합니다.

R3F는:

```txt
Three.js 렌더링
```

합니다.

---

# ReactDOM과 비교

```txt
ReactDOM
→ HTML 렌더링

R3F
→ Three.js 렌더링
```

---

# 실제 내부 흐름

```txt
JSX
→ React Fiber
→ R3F reconciler
→ Three.js 객체 생성
→ WebGLRenderer
→ GPU
```

---

# Drei란 무엇인가

drei는:

```txt
R3F helper 모음
```

입니다.

---

# 왜 필요한가

Three.js는 기본적으로:

```txt
매우 low-level
```

입니다.

drei가 이를 단순화.

---

# 실무에서 중요한 감각

R3F를 잘하려면 결국:

```txt
Three.js 이해
```

가 중요.

---

# 왜 중요한가

문제가 발생하면 결국:

```txt
Three.js 레벨
```

까지 내려가야 함.

---

# Shader를 이해해야 하는 이유

현대 3D 대부분은:

```txt
GPU Shader 기반
```

입니다.

---

# 결국 3D 핵심은

```txt
수학
GPU
Shader
```

입니다.

---

# Three.js 핵심 철학

Three.js는:

```txt
WebGL 복잡함을 추상화
```

합니다.

---

# R3F 핵심 철학

R3F는:

```txt
Three.js를 React화
```

합니다.

---

# 실무에서 매우 중요한 흐름

```txt
React
→ R3F
→ Three.js
→ WebGL
→ GPU
```

구조 이해가 중요.

---

# 앞으로 중요한 기술 흐름

```txt
WebGPU
Shader
GPU Compute
TSL
```

등.

---

# 결국 최고의 R3F 개발자란

```txt
React
+
Three.js
+
Shader
+
GPU 이해
```

가능한 사람.

---

# 프론트엔드 개발자에게 큰 기회

이 영역은:

```txt
매우 희소한 영역
```

입니다.

즉:

```txt
프론트 + GPU + 3D
```

융합 가능.

---

# 실무 핵심 감각

좋은 3D 개발자는:

```txt
예쁜 화면
+
빠른 성능
+
좋은 구조
```

모두 고려합니다.

---

# 이번 단계 핵심 정리

```txt
R3F는 Three.js wrapper
Three.js 핵심 = Scene + Camera + Renderer
Object3D = 모든 3D 객체 부모
Matrix = 3D 변환 핵심
GPU Pipeline = Shader 기반 렌더링
R3F reconciler = React ↔ Three.js 연결
R3F를 잘하려면 Three.js 이해 중요
현대 3D 핵심은 GPU + Shader
```
