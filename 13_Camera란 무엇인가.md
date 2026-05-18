# Camera란 무엇인가

Camera는:

```txt
3D 세계를 바라보는 눈
```

입니다.

3D 공간에는 물체가 존재하지만:

```txt
카메라가 없으면 화면에 보이지 않음
```

니다.

즉:

```txt
카메라가 보는 장면
```

이 최종 화면으로 출력됩니다.

---

# 왜 Camera가 중요한가

실제 3D 서비스에서:

```txt
사용자가 무엇을 보느냐
```

는 매우 중요합니다.

즉:

```txt
카메라 연출
```

은 3D 퀄리티 핵심입니다.

---

# 이번 단계에서 배우는 것

```txt
PerspectiveCamera
OrthographicCamera
FOV
near
far
camera position
lookAt
OrbitControls
camera animation
```

---

# 가장 기본 Camera

R3F의 Canvas는 기본적으로:

```txt
PerspectiveCamera
```

를 자동 생성합니다.

---

# PerspectiveCamera란 무엇인가

```txt
원근감이 있는 카메라
```

입니다.

쉽게 말하면:

```txt
사람 눈과 비슷한 카메라
```

입니다.

---

# 특징

가까운 물체:

```txt
크게 보임
```

---

# 먼 물체

```txt
작게 보임
```

---

# 실제 현실과 동일

즉:

```txt
현실적인 3D 표현
```

가능.

---

# 기본 camera 설정

```jsx
<Canvas
  camera={{
    position: [0, 0, 5],
    fov: 50,
  }}
>
```

---

# position이란 무엇인가

카메라 위치입니다.

---

# 예시

```jsx
position={[0,0,5]}
```

의 의미:

```txt
카메라를 뒤쪽 z=5 위치에 둠
```

입니다.

---

# 왜 z값이 중요한가

카메라가 너무 가까우면:

```txt
물체 안쪽에 들어감
```

니다.

즉:

```txt
물체가 안 보임
```

상황 발생 가능.

---

# fov란 무엇인가

FOV는:

```txt
Field of View
```

입니다.

즉:

```txt
시야각
```

입니다.

---

# fov가 작으면

```txt
줌인 느낌
```

입니다.

예시:

```jsx
fov: 20
```

---

# fov가 크면

```txt
광각 느낌
```

입니다.

예시:

```jsx
fov: 100
```

---

# fov 실무 감각

## 작은 FOV

```txt
영화 느낌
망원 렌즈 느낌
```

---

# 큰 FOV

```txt
게임 느낌
속도감 증가
```

---

# near란 무엇인가

```txt
가까운 렌더링 거리
```

입니다.

---

# near 예시

```jsx
near: 0.1
```

의 의미:

```txt
카메라에서 0.1보다 가까운 것은 안 보임
```

입니다.

---

# far란 무엇인가

```txt
먼 렌더링 거리
```

입니다.

---

# far 예시

```jsx
far: 1000
```

의 의미:

```txt
1000보다 먼 것은 안 보임
```

입니다.

---

# 왜 near/far가 중요한가

3D 렌더링은:

```txt
깊이 계산(depth)
```

을 합니다.

near/far 범위가 너무 크면:

```txt
depth precision 문제
```

발생 가능.

---

# lookAt이란 무엇인가

카메라가:

```txt
어디를 바라볼 것인가
```

입니다.

---

# 기본적으로는

Canvas 기본 카메라는:

```txt
원점(0,0,0)
```

을 바라봅니다.

---

# useThree란 무엇인가

R3F 내부 상태 접근 Hook입니다.

---

# camera 직접 접근

```jsx
const { camera } = useThree();
```

---

# camera lookAt 예시

```jsx
camera.lookAt(0,0,0);
```

---

# 의미

```txt
원점을 바라보게 설정
```

입니다.

---

# 최종 파일 구조

```txt
src/
  App.jsx
  components/
    CameraScene.jsx
```

---

# CameraScene 컴포넌트 만들기

## 파일 생성

```txt
src/components/CameraScene.jsx
```

---

# CameraScene 전체 코드

## `src/components/CameraScene.jsx`

```jsx
export default function CameraScene() {
  return (
    <>
      {/*
        중앙 박스
      */}
      <mesh position={[0, 0, 0]}>
        <boxGeometry args={[2, 2, 2]} />

        <meshStandardMaterial
          color="orange"
        />
      </mesh>

      {/*
        오른쪽 구체
      */}
      <mesh position={[5, 0, 0]}>
        <sphereGeometry
          args={[1, 32, 32]}
        />

        <meshStandardMaterial
          color="hotpink"
        />
      </mesh>

      {/*
        왼쪽 원뿔
      */}
      <mesh position={[-5, 0, 0]}>
        <coneGeometry
          args={[1, 2, 32]}
        />

        <meshStandardMaterial
          color="skyblue"
        />
      </mesh>
    </>
  );
}
```

---

# App 컴포넌트 수정

## `src/App.jsx`

```jsx
import { Canvas }
  from "@react-three/fiber";

import {
  OrbitControls
} from "@react-three/drei";

import CameraScene
  from "./components/CameraScene";

export default function App() {
  return (
    <div style={{
      width: "100vw",
      height: "100vh"
    }}>
      <Canvas
        camera={{
          position: [0, 3, 10],
          fov: 50,
          near: 0.1,
          far: 1000,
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
          intensity={2}
        />

        <CameraScene />

        {/*
          카메라 조작
        */}
        <OrbitControls />
      </Canvas>
    </div>
  );
}
```

---

# 실행 결과

```txt
카메라로 여러 오브젝트를 바라보는 장면 출력
```

됩니다.

---

# OrbitControls와 Camera 관계

OrbitControls는 내부적으로:

```txt
camera position
camera rotation
```

을 계속 수정합니다.

즉:

```txt
카메라를 움직이는 시스템
```

입니다.

---

# OrthographicCamera란 무엇인가

```txt
원근감 없는 카메라
```

입니다.

---

# 특징

멀리 있어도:

```txt
크기 변화 없음
```

입니다.

---

# 어디에 사용하는가

```txt
2D 게임
건축도면
UI
CAD
전략게임
```

---

# Perspective vs Orthographic

## Perspective

```txt
현실적
원근감 존재
```

---

# Orthographic

```txt
정확한 크기 유지
원근감 없음
```

---

# OrthographicCamera 예시

```jsx
<OrthographicCamera
  makeDefault
  position={[0,0,10]}
  zoom={100}
/>
```

---

# makeDefault란 무엇인가

```txt
기본 카메라로 사용
```

입니다.

---

# camera animation

실무에서는 카메라 animation 매우 많습니다.

예시:

```txt
시네마틱
게임 연출
스크롤 연동
인트로 animation
```

---

# camera 이동 예시

```jsx
useFrame(() => {
  camera.position.x += 0.01;
});
```

---

# camera lerp animation

```jsx
camera.position.x =
  THREE.MathUtils.lerp(
    camera.position.x,
    targetX,
    0.1
  );
```

---

# 결과

```txt
부드러운 카메라 이동
```

입니다.

---

# 왜 카메라가 중요한가

실제로:

```txt
같은 scene이라도
카메라 연출에 따라
완전히 다르게 보임
```

니다.

---

# 게임 엔진에서도 핵심

Unity
Unreal
Three.js

모두:

```txt
카메라 시스템
```

매우 중요합니다.

---

# 실무에서 자주 사용하는 카메라 종류

```txt
Follow Camera
TPS Camera
FPS Camera
Orbit Camera
Cinematic Camera
Isometric Camera
```

---

# Follow Camera란 무엇인가

```txt
캐릭터를 따라가는 카메라
```

입니다.

---

# FPS Camera

```txt
1인칭 카메라
```

입니다.

---

# TPS Camera

```txt
3인칭 카메라
```

입니다.

---

# Isometric Camera

```txt
등각 투영 카메라
```

입니다.

대표 예시:

```txt
디아블로
스타크래프트
```

---

# 실무에서 매우 중요한 감각

좋은 3D 경험은 결국:

```txt
좋은 카메라 연출
```

에서 많이 결정됩니다.

---

# 이번 단계 핵심 정리

```txt
Camera = 3D 세계를 보는 눈
PerspectiveCamera = 현실적인 원근감
OrthographicCamera = 원근감 없음
fov = 시야각
near/far = 렌더링 거리
lookAt = 바라보는 방향
OrbitControls = 카메라 조작
camera animation = 실무 핵심
```
