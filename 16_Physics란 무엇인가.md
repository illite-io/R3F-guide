# Physics란 무엇인가

Physics는:

```txt
현실 세계 물리 법칙 시뮬레이션
```

입니다.

쉽게 말하면:

```txt
중력
충돌
밀기
떨어짐
반동
```

같은 현상을 구현합니다.

---

# 왜 Physics가 중요한가

실제 3D 서비스 대부분은:

```txt
현실적인 움직임
```

이 필요합니다.

예시:

```txt
게임
메타버스
VR
시뮬레이터
3D 인터랙션
```

즉:

```txt
Physics는 실무 핵심
```

입니다.

---

# 이번 단계에서 배우는 것

```txt
react-three-rapier
Physics
RigidBody
Collider
gravity
collision
restitution
friction
fixed body
dynamic body
```

---

# 왜 직접 물리를 구현하지 않는가

물리는 매우 복잡합니다.

예시:

```txt
충돌 계산
중력 계산
반발력 계산
마찰 계산
```

즉:

```txt
물리 엔진 사용
```

합니다.

---

# R3F에서 가장 많이 사용하는 Physics 엔진

현재 많이 사용하는 것은:

```txt
@react-three/rapier
```

입니다.

---

# 설치하기

```bash
npm install @react-three/rapier
```

---

# Rapier란 무엇인가

```txt
Rust 기반 고성능 물리 엔진
```

입니다.

즉:

```txt
매우 빠른 Physics
```

가능.

---

# Physics 기본 구조

Physics 시스템에서는 보통:

```txt
RigidBody
Collider
```

를 사용합니다.

---

# RigidBody란 무엇인가

```txt
물리 적용 객체
```

입니다.

---

# Collider란 무엇인가

```txt
충돌 판정 영역
```

입니다.

---

# 가장 중요한 이해

mesh는:

```txt
보이는 객체
```

입니다.

RigidBody는:

```txt
물리 객체
```

입니다.

---

# 기본 Physics Scene

## `src/components/PhysicsScene.jsx`

```jsx
import {
  Physics,
  RigidBody
} from "@react-three/rapier";

export default function PhysicsScene() {
  return (
    /*
      Physics world 생성
    */
    <Physics>
      {/*
        떨어지는 박스
      */}
      <RigidBody>
        <mesh position={[0, 5, 0]}>
          <boxGeometry args={[2,2,2]} />

          <meshStandardMaterial
            color="orange"
          />
        </mesh>
      </RigidBody>

      {/*
        바닥
      */}
      <RigidBody type="fixed">
        <mesh
          position={[0, -2, 0]}
        >
          <boxGeometry
            args={[20,1,20]}
          />

          <meshStandardMaterial
            color="gray"
          />
        </mesh>
      </RigidBody>
    </Physics>
  );
}
```

---

# 실행 결과

```txt
박스가 아래로 떨어짐
```

니다.

---

# 왜 떨어지는가

Physics 기본 중력:

```txt
gravity
```

가 적용되기 때문입니다.

---

# 기본 gravity 값

기본적으로:

```txt
y = -9.81
```

입니다.

즉:

```txt
현실 지구 중력 비슷
```

합니다.

---

# Physics 컴포넌트 역할

```jsx
<Physics>
```

는:

```txt
물리 세계 생성
```

입니다.

즉:

```txt
Physics simulation 시작
```

입니다.

---

# type="fixed"란 무엇인가

```txt
움직이지 않는 물체
```

입니다.

예시:

```txt
바닥
벽
건물
```

---

# 기본 RigidBody 타입

기본값은:

```txt
dynamic
```

입니다.

즉:

```txt
중력 영향 받음
충돌 가능
움직임 가능
```

입니다.

---

# Dynamic Body 특징

```txt
떨어짐
밀림
회전
충돌
```

가능.

---

# Fixed Body 특징

```txt
절대 움직이지 않음
```

입니다.

---

# Kinematic Body란 무엇인가

```txt
코드로 직접 움직이는 body
```

입니다.

---

# 어디에 사용하는가

```txt
움직이는 플랫폼
엘리베이터
자동문
```

등.

---

# restitution이란 무엇인가

```txt
반발력
```

입니다.

---

# restitution 예시

```jsx
<RigidBody restitution={1}>
```

---

# 결과

```txt
통통 튀는 물체
```

입니다.

---

# restitution 값

## 0

```txt
거의 안 튐
```

---

# 1

```txt
매우 많이 튐
```

---

# friction이란 무엇인가

```txt
마찰력
```

입니다.

---

# friction 예시

```jsx
<RigidBody friction={2}>
```

---

# 결과

```txt
잘 안 미끄러짐
```

입니다.

---

# Collider 종류

Rapier는 다양한 collider 지원.

---

# Cuboid Collider

```txt
박스 충돌
```

---

# Ball Collider

```txt
구체 충돌
```

---

# Capsule Collider

```txt
캐릭터 충돌
```

---

# 자동 Collider

기본적으로:

```txt
mesh 기반 자동 생성
```

됩니다.

---

# collider 직접 지정

```jsx
<RigidBody colliders="ball">
```

---

# 의미

```txt
구체 collider 사용
```

입니다.

---

# 최종 파일 구조

```txt
src/
  App.jsx
  components/
    PhysicsScene.jsx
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

import PhysicsScene
  from "./components/PhysicsScene";

export default function App() {
  return (
    <div style={{
      width: "100vw",
      height: "100vh"
    }}>
      <Canvas
        camera={{
          position: [8, 8, 8],
          fov: 50,
        }}
      >
        <ambientLight intensity={0.5} />

        <directionalLight
          position={[5,10,5]}
          intensity={2}
        />

        <PhysicsScene />

        <OrbitControls />
      </Canvas>
    </div>
  );
}
```

---

# collision event

물리 충돌 이벤트도 가능합니다.

---

# onCollisionEnter 예시

```jsx
<RigidBody
  onCollisionEnter={() => {
    console.log("충돌!");
  }}
>
```

---

# 결과

```txt
물체 충돌 시 이벤트 실행
```

입니다.

---

# applyImpulse란 무엇인가

```txt
순간 힘 적용
```

입니다.

---

# 예시

```jsx
rigidBodyRef.current.applyImpulse(
  { x: 0, y: 10, z: 0 }
);
```

---

# 결과

```txt
위로 튕겨 오름
```

입니다.

---

# 왜 중요한가

게임 대부분은:

```txt
힘 기반 이동
```

입니다.

---

# applyTorqueImpulse란 무엇인가

```txt
회전 힘 적용
```

입니다.

---

# 결과

```txt
빙글빙글 회전
```

가능.

---

# sleeping이란 무엇인가

Physics 최적화 개념입니다.

---

# 의미

움직이지 않는 객체는:

```txt
계산 중지
```

입니다.

---

# 왜 중요한가

Physics는 CPU 비용이 큽니다.

즉:

```txt
최적화 필수
```

입니다.

---

# Physics Debug 보기

매우 유용한 기능.

---

# Debug 예시

```jsx
<Physics debug>
```

---

# 결과

```txt
Collider 영역 시각화
```

됩니다.

---

# 왜 중요한가

Physics 문제는 보통:

```txt
Collider 문제
```

가 많기 때문입니다.

---

# Character Controller란 무엇인가

게임 캐릭터 이동 시스템입니다.

---

# 보통 사용하는 collider

```txt
Capsule Collider
```

입니다.

왜냐하면:

```txt
부드럽게 이동
```

가능하기 때문입니다.

---

# 실무에서 Physics 많이 사용하는 곳

```txt
FPS 게임
레이싱 게임
VR
3D 인터랙션
시뮬레이션
```

---

# Physics 비용이 큰 이유

Physics는 내부적으로:

```txt
충돌 검사
힘 계산
회전 계산
```

계속 수행합니다.

즉:

```txt
CPU 비용 큼
```

니다.

---

# 실무 최적화

보통:

```txt
Collider 단순화
sleep 사용
object pooling
```

등 사용.

---

# object pooling이란 무엇인가

```txt
객체 재사용
```

입니다.

총알 게임에서 많이 사용.

---

# Blender와 Physics 관계

Blender에서도:

```txt
RigidBody Physics
```

지원합니다.

---

# 게임 엔진도 동일

Unity
Unreal
Three.js

모두 핵심은:

```txt
Physics 시스템
```

입니다.

---

# 웹 3D 실무 핵심 감각

좋은 Physics는:

```txt
현실감
무게감
몰입감
```

을 크게 증가시킵니다.

---

# 이번 단계 핵심 정리

```txt
Physics = 현실 물리 시뮬레이션
RigidBody = 물리 객체
Collider = 충돌 영역
dynamic = 움직이는 객체
fixed = 고정 객체
gravity = 중력
restitution = 반발력
friction = 마찰력
applyImpulse = 힘 적용
Physics는 CPU 비용 큼
```
