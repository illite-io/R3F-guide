# Geometry란 무엇인가

`geometry`는:

```txt
3D 물체의 모양 데이터
```

입니다.

쉽게 말하면:

```txt
물체의 뼈대
```

입니다.

Three.js와 R3F에서 mesh는 보통:

```txt
geometry + material
```

조합으로 만들어집니다.

---

# geometry가 왜 중요한가

3D 세계의 모든 물체는 결국:

```txt
점(Vertex)
선(Edge)
면(Face)
```

으로 구성됩니다.

geometry는:

```txt
이 점과 면의 구조
```

를 담고 있습니다.

즉:

```txt
geometry가 물체 형태 자체
```

입니다.

---

# 이번 단계에서 배우는 것

```txt
boxGeometry
sphereGeometry
planeGeometry
cylinderGeometry
coneGeometry
torusGeometry
geometry args
segments
vertex 개념
```

---

# mesh 구조 다시 이해

```jsx
<mesh>
  <geometry />
  <material />
</mesh>
```

---

# geometry 역할

```txt
모양 생성
```

---

# material 역할

```txt
표면 표현
```

---

# 가장 중요한 이해

geometry만 있으면:

```txt
뼈대만 존재
```

합니다.

material만 있으면:

```txt
표면만 존재
```

합니다.

둘이 합쳐져야:

```txt
실제 보이는 3D 물체
```

가 됩니다.

---

# boxGeometry란 무엇인가

```jsx
<boxGeometry args={[1,1,1]} />
```

의 의미:

```txt
가로 1
세로 1
깊이 1
```

크기의 박스를 생성합니다.

---

# sphereGeometry란 무엇인가

```jsx
<sphereGeometry args={[1,32,32]} />
```

의 의미:

```txt
반지름 1
가로 분할 32
세로 분할 32
```

입니다.

---

# 분할(segment)이 중요한 이유

분할이 많을수록:

```txt
더 부드러운 형태
```

가 됩니다.

하지만:

```txt
vertex 수 증가
성능 비용 증가
```

가 발생합니다.

---

# planeGeometry란 무엇인가

```jsx
<planeGeometry args={[5,5]} />
```

의 의미:

```txt
가로 5
세로 5
```

크기의 평면 생성입니다.

보통:

```txt
바닥
벽
UI
물
```

표현에 많이 사용합니다.

---

# cylinderGeometry란 무엇인가

```jsx
<cylinderGeometry args={[1,1,2,32]} />
```

의 의미:

```txt
위 반지름 1
아래 반지름 1
높이 2
분할 32
```

입니다.

---

# coneGeometry란 무엇인가

```jsx
<coneGeometry args={[1,2,32]} />
```

의 의미:

```txt
반지름 1
높이 2
분할 32
```

입니다.

---

# torusGeometry란 무엇인가

```jsx
<torusGeometry args={[1,0.3,16,100]} />
```

의 의미:

```txt
도넛 반지름 1
튜브 두께 0.3
세로 분할 16
가로 분할 100
```

입니다.

---

# 최종 파일 구조

```txt
src/
  App.jsx
  components/
    GeometryShowcase.jsx
```

---

# GeometryShowcase 컴포넌트 만들기

## 파일 생성

```txt
src/components/GeometryShowcase.jsx
```

---

# GeometryShowcase 전체 코드

## `src/components/GeometryShowcase.jsx`

```jsx
export default function GeometryShowcase() {
  return (
    <>
      {/*
        박스
      */}
      <mesh position={[-6, 2, 0]}>
        <boxGeometry args={[1, 1, 1]} />
        <meshStandardMaterial color="orange" />
      </mesh>

      {/*
        구
      */}
      <mesh position={[-3, 2, 0]}>
        <sphereGeometry
          args={[1, 32, 32]}
        />
        <meshStandardMaterial color="hotpink" />
      </mesh>

      {/*
        평면
      */}
      <mesh position={[0, 2, 0]}>
        <planeGeometry args={[2, 2]} />
        <meshStandardMaterial color="skyblue" />
      </mesh>

      {/*
        원기둥
      */}
      <mesh position={[3, 2, 0]}>
        <cylinderGeometry
          args={[1, 1, 2, 32]}
        />
        <meshStandardMaterial color="green" />
      </mesh>

      {/*
        원뿔
      */}
      <mesh position={[6, 2, 0]}>
        <coneGeometry
          args={[1, 2, 32]}
        />
        <meshStandardMaterial color="purple" />
      </mesh>

      {/*
        도넛
      */}
      <mesh position={[0, -3, 0]}>
        <torusGeometry
          args={[1.5, 0.5, 16, 100]}
        />
        <meshStandardMaterial color="yellow" />
      </mesh>
    </>
  );
}
```

---

# App 컴포넌트 수정

## `src/App.jsx`

```jsx
import { Canvas } from "@react-three/fiber";

import GeometryShowcase
  from "./components/GeometryShowcase";

export default function App() {
  return (
    <div style={{ width: "100vw", height: "100vh" }}>
      <Canvas
        camera={{
          position: [0, 0, 15],
          fov: 50,
        }}
      >
        {/*
          전체 조명
        */}
        <ambientLight intensity={0.5} />

        {/*
          방향 조명
        */}
        <directionalLight
          position={[5, 5, 5]}
          intensity={1}
        />

        {/*
          geometry 예제들
        */}
        <GeometryShowcase />
      </Canvas>
    </div>
  );
}
```

---

# 실행 결과

```txt
다양한 3D 형태 출력
```

됩니다.

---

# vertex란 무엇인가

3D 물체는 결국:

```txt
점(Vertex)
```

들의 집합입니다.

예시:

```txt
정육면체 모서리 점들
```

입니다.

---

# face란 무엇인가

vertex들을 연결한:

```txt
면(Face)
```

입니다.

보통 GPU는 내부적으로:

```txt
삼각형 단위
```

로 렌더링합니다.

---

# 왜 triangle 기반인가

GPU는:

```txt
삼각형 계산 최적화
```

가 매우 잘 되어 있습니다.

그래서 대부분의 3D 모델은:

```txt
triangle mesh
```

입니다.

---

# segment가 많아질수록

예시:

```jsx
<sphereGeometry args={[1,8,8]} />
```

결과:

```txt
각진 구
```

입니다.

---

# segment 증가

```jsx
<sphereGeometry args={[1,64,64]} />
```

결과:

```txt
매우 부드러운 구
```

입니다.

---

# 하지만 성능 비용 증가

segment가 많아지면:

```txt
vertex 증가
triangle 증가
GPU 계산 증가
```

합니다.

즉:

```txt
너무 높이면 성능 문제
```

가 발생합니다.

---

# 실무에서 중요한 개념

3D 개발은 결국:

```txt
퀄리티 vs 성능
```

균형입니다.

예시:

```txt
모바일:
낮은 polygon

PC:
높은 polygon
```

---

# polygon이란 무엇인가

polygon은 쉽게 말하면:

```txt
면 개수
```

입니다.

---

# low poly 스타일

게임에서 일부러:

```txt
각진 형태
```

를 사용하는 경우도 많습니다.

예시:

```txt
Low Poly Art
Stylized Game
```

---

# geometry 재사용

실무에서는 geometry를 재사용합니다.

왜냐하면:

```txt
메모리 절약
GPU 최적화
```

가능하기 때문입니다.

---

# geometry 직접 생성도 가능

Three.js에서는 직접 vertex를 넣어서:

```txt
커스텀 geometry
```

생성도 가능합니다.

예시:

```txt
지형 생성
파티클 시스템
커스텀 모델
```

---

# geometry와 Blender 관계

Blender에서 만든 모델도 결국:

```txt
geometry 데이터
```

입니다.

즉:

```txt
Blender 모델
=
vertex 집합
```

입니다.

---

# geometry와 glTF

실무에서는 보통:

```txt
glTF
GLB
```

형태로 geometry를 가져옵니다.

왜냐하면:

```txt
모델링 툴 연동 가능
```

하기 때문입니다.

---

# 이번 단계 핵심 정리

```txt
geometry = 물체 모양 데이터
vertex = 점
face = 면
segment = 분할 수
분할 많을수록 부드러움
하지만 성능 비용 증가
mesh = geometry + material
실무는 polygon 최적화 매우 중요
```
