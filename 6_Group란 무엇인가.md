# Group란 무엇인가

`group`는:

```txt
여러 3D 객체를 하나로 묶는 컨테이너
```

입니다.

쉽게 말하면:

```txt
3D용 div
```

같은 개념입니다.

---

# 왜 group가 중요한가

실제 3D 개발에서는:

```txt
하나의 물체가
여러 mesh로 구성
```

되는 경우가 매우 많습니다.

예시:

```txt
자동차
캐릭터
건물
로봇
무기
```

즉:

```txt
여러 mesh를 하나처럼 움직여야 함
```

입니다.

이때 `group`를 사용합니다.

---

# 이번 단계에서 배우는 것

```txt
group
부모-자식 구조
계층 구조
transform 전파
position inheritance
rotation inheritance
scale inheritance
```

---

# Three.js의 핵심 구조

Three.js는 기본적으로:

```txt
Scene Graph 구조
```

입니다.

즉:

```txt
부모 안에 자식 존재 가능
```

합니다.

예시:

```txt
자동차
 ├ 바퀴1
 ├ 바퀴2
 ├ 바퀴3
 └ 바퀴4
```

---

# group 기본 문법

```jsx
<group>
  <mesh />
  <mesh />
</group>
```

---

# 가장 중요한 개념

group는:

```txt
자식들에게 transform 전달
```

합니다.

즉:

```txt
position
rotation
scale
```

이 자식 전체에 영향을 줍니다.

---

# 예시 이해

```jsx
<group position={[3,0,0]}>
  <mesh />
</group>
```

의 의미:

```txt
group 전체를 오른쪽으로 이동
```

입니다.

즉 내부 mesh도 같이 이동합니다.

---

# 최종 파일 구조

```txt
src/
  App.jsx
  components/
    Robot.jsx
```

---

# Robot 컴포넌트 만들기

## 파일 생성

```txt
src/components/Robot.jsx
```

---

# Robot 전체 코드

## `src/components/Robot.jsx`

```jsx
export default function Robot() {
  return (
    /*
      group:
      여러 mesh를 하나로 묶음
    */
    <group>
      {/*
        머리
      */}
      <mesh position={[0, 1.5, 0]}>
        <boxGeometry args={[1, 1, 1]} />
        <meshStandardMaterial color="orange" />
      </mesh>

      {/*
        몸통
      */}
      <mesh position={[0, 0, 0]}>
        <boxGeometry args={[2, 2, 1]} />
        <meshStandardMaterial color="skyblue" />
      </mesh>

      {/*
        왼팔
      */}
      <mesh position={[-1.8, 0, 0]}>
        <boxGeometry args={[0.5, 2, 0.5]} />
        <meshStandardMaterial color="hotpink" />
      </mesh>

      {/*
        오른팔
      */}
      <mesh position={[1.8, 0, 0]}>
        <boxGeometry args={[0.5, 2, 0.5]} />
        <meshStandardMaterial color="hotpink" />
      </mesh>

      {/*
        왼다리
      */}
      <mesh position={[-0.5, -2, 0]}>
        <boxGeometry args={[0.7, 2, 0.7]} />
        <meshStandardMaterial color="green" />
      </mesh>

      {/*
        오른다리
      */}
      <mesh position={[0.5, -2, 0]}>
        <boxGeometry args={[0.7, 2, 0.7]} />
        <meshStandardMaterial color="green" />
      </mesh>
    </group>
  );
}
```

---

# group 내부 position 이해

중요한 개념입니다.

group 내부 mesh들의 position은:

```txt
group 기준 상대좌표
```

입니다.

---

# 예시

```jsx
<group position={[5,0,0]}>
  <mesh position={[1,0,0]} />
</group>
```

실제 mesh 위치는:

```txt
x = 6
```

입니다.

왜냐하면:

```txt
group x=5
+
mesh x=1
```

이기 때문입니다.

---

# App 컴포넌트 수정

## `src/App.jsx`

```jsx
import { Canvas } from "@react-three/fiber";

import Robot from "./components/Robot";

export default function App() {
  return (
    <div style={{ width: "100vw", height: "100vh" }}>
      <Canvas
        camera={{
          position: [0, 0, 12],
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
          로봇 출력
        */}
        <Robot />
      </Canvas>
    </div>
  );
}
```

---

# 실행 결과

```txt
박스 여러 개로 만든 로봇 출력
```

됩니다.

---

# group position 적용

이제 group 전체 이동이 가능합니다.

예시:

```jsx
<group position={[3,0,0]}>
```

의 의미:

```txt
로봇 전체 이동
```

입니다.

---

# group rotation 적용

```jsx
<group rotation={[0,1,0]}>
```

의 의미:

```txt
전체 로봇 회전
```

입니다.

---

# group scale 적용

```jsx
<group scale={2}>
```

의 의미:

```txt
로봇 전체 2배 확대
```

입니다.

---

# 부모 transform 전파

Three.js는 부모 transform을 자식에게 전달합니다.

즉:

```txt
부모 position
부모 rotation
부모 scale
```

이 자식 전체에 적용됩니다.

---

# 실무에서 group가 매우 중요한 이유

실제 3D 서비스는 대부분:

```txt
복합 객체
```

입니다.

예시:

```txt
캐릭터
차량
총기
건물
우주선
```

즉:

```txt
group 구조 필수
```

입니다.

---

# group와 React 컴포넌트 관계

실무에서는 보통:

```txt
컴포넌트 하나 = 하나의 group
```

형태가 많습니다.

예시:

```jsx
<Player />
<Car />
<Enemy />
<Building />
```

내부는 대부분:

```jsx
<group>
```

구조입니다.

---

# useRef와 group

group도 ref 연결 가능합니다.

예시:

```jsx
const groupRef = useRef();

<group ref={groupRef}>
```

---

# group 애니메이션

```jsx
useFrame(() => {
  groupRef.current.rotation.y += 0.01;
});
```

의 의미:

```txt
group 전체 회전
```

입니다.

즉:

```txt
로봇 전체 회전
```

가능합니다.

---

# 실무에서 매우 많이 사용하는 패턴

```txt
group + useFrame
```

조합입니다.

예시:

```txt
캐릭터 이동
적 이동
차량 이동
행성 회전
카메라 리그
```

---

# Scene Graph란 무엇인가

Three.js는 내부적으로:

```txt
트리 구조(Scene Graph)
```

를 사용합니다.

즉:

```txt
부모 → 자식 → 손자
```

계층 구조입니다.

---

# 실제 게임 엔진도 동일

Unity
Unreal
Three.js

모두 기본적으로:

```txt
계층 구조
```

를 사용합니다.

즉:

```txt
group 개념은
3D 엔진 핵심 개념
```

입니다.

---

# 이번 단계 핵심 정리

```txt
group = 여러 객체 묶기
group = 3D용 div
부모 transform은 자식에게 전달
position/rotation/scale inheritance 발생
실무 대부분은 group 기반 구조
Scene Graph = 계층 구조
```
