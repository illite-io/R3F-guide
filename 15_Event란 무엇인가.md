# Event란 무엇인가

Event는:

```txt
사용자 입력 처리 시스템
```

입니다.

쉽게 말하면:

```txt
3D 물체 클릭
마우스 오버
드래그
터치
```

같은 상호작용입니다.

---

# 왜 Event가 중요한가

실제 3D 서비스는 대부분:

```txt
사용자와 상호작용
```

합니다.

예시:

```txt
3D 게임
제품 뷰어
메타버스
3D UI
건축 뷰어
```

즉:

```txt
인터랙션 핵심
```

입니다.

---

# 이번 단계에서 배우는 것

```txt
onClick
onPointerOver
onPointerOut
onPointerMove
onPointerDown
onPointerUp
raycaster
hover effect
drag interaction
```

---

# R3F Event 특징

놀랍게도:

```txt
HTML 이벤트처럼 사용 가능
```

합니다.

예시:

```jsx
<mesh onClick={() => {}} />
```

---

# 왜 가능한가

R3F 내부에서:

```txt
Raycaster 시스템
```

을 사용하기 때문입니다.

---

# Raycaster란 무엇인가

매우 중요한 Three.js 개념입니다.

---

# Raycaster 의미

```txt
카메라에서 마우스 방향으로
보이지 않는 광선(ray) 발사
```

입니다.

---

# 그리고 수행하는 일

```txt
어떤 물체와 충돌했는지 검사
```

합니다.

즉:

```txt
3D 클릭 판정
```

가능.

---

# 가장 기본 click 이벤트

## `src/components/InteractiveBox.jsx`

```jsx
import { useState }
  from "react";

export default function InteractiveBox() {
  /*
    색상 상태
  */
  const [color, setColor]
    = useState("orange");

  return (
    <mesh
      /*
        클릭 시 실행
      */
      onClick={() => {
        setColor("hotpink");
      }}
    >
      <boxGeometry args={[2,2,2]} />

      <meshStandardMaterial
        color={color}
      />
    </mesh>
  );
}
```

---

# 실행 결과

```txt
박스를 클릭하면 색상 변경
```

됩니다.

---

# 왜 React state를 사용하는가

이번에는:

```txt
UI 상태 변경
```

이기 때문입니다.

즉:

```txt
클릭 → 색상 변경 → 리렌더링
```

구조.

---

# hover 이벤트

매우 자주 사용하는 패턴입니다.

---

# onPointerOver란 무엇인가

```txt
마우스가 올라감
```

입니다.

---

# onPointerOut이란 무엇인가

```txt
마우스가 벗어남
```

입니다.

---

# hover 예제

## `src/components/HoverSphere.jsx`

```jsx
import { useState }
  from "react";

export default function HoverSphere() {
  const [hovered, setHovered]
    = useState(false);

  return (
    <mesh
      position={[4,0,0]}

      onPointerOver={() => {
        setHovered(true);
      }}

      onPointerOut={() => {
        setHovered(false);
      }}
    >
      <sphereGeometry
        args={[1,32,32]}
      />

      <meshStandardMaterial
        /*
          hover 상태면 pink
        */
        color={
          hovered
            ? "hotpink"
            : "skyblue"
        }
      />
    </mesh>
  );
}
```

---

# 실행 결과

```txt
마우스 올리면 색상 변경
```

됩니다.

---

# cursor 변경

실무에서 매우 중요.

---

# hover 시 cursor 변경

```jsx
onPointerOver={() => {
  document.body.style.cursor =
    "pointer";
}}

onPointerOut={() => {
  document.body.style.cursor =
    "default";
}}
```

---

# 왜 중요한가

사용자는:

```txt
클릭 가능한지
```

알아야 하기 때문입니다.

---

# onPointerMove란 무엇인가

```txt
마우스 이동 이벤트
```

입니다.

---

# 실무 사용 예시

```txt
드래그
회전
그리기
카메라 이동
```

---

# onPointerDown이란 무엇인가

```txt
마우스 누름
```

입니다.

---

# onPointerUp이란 무엇인가

```txt
마우스 뗌
```

입니다.

---

# Drag 기본 개념

드래그는 보통:

```txt
누름 시작
→ 이동
→ 뗌 종료
```

구조입니다.

---

# Drag 예제

## `src/components/DragBox.jsx`

```jsx
import { useRef }
  from "react";

import { useFrame }
  from "@react-three/fiber";

export default function DragBox() {
  const meshRef = useRef();

  return (
    <mesh
      ref={meshRef}

      onPointerMove={(e) => {
        /*
          마우스 x 좌표 기반 이동
        */
        meshRef.current.position.x =
          e.point.x;
      }}
    >
      <boxGeometry args={[1,1,1]} />

      <meshStandardMaterial
        color="green"
      />
    </mesh>
  );
}
```

---

# e.point란 무엇인가

매우 중요한 개념입니다.

---

# e.point 의미

```txt
Raycaster 충돌 위치
```

입니다.

즉:

```txt
3D 공간 실제 좌표
```

입니다.

---

# 왜 중요한가

HTML 이벤트는:

```txt
2D 좌표
```

입니다.

하지만 R3F는:

```txt
3D 공간 좌표
```

를 제공합니다.

---

# 최종 파일 구조

```txt
src/
  App.jsx
  components/
    InteractiveBox.jsx
    HoverSphere.jsx
    DragBox.jsx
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

import InteractiveBox
  from "./components/InteractiveBox";

import HoverSphere
  from "./components/HoverSphere";

import DragBox
  from "./components/DragBox";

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
        }}
      >
        <ambientLight intensity={0.5} />

        <directionalLight
          position={[5,5,5]}
          intensity={2}
        />

        <InteractiveBox />

        <HoverSphere />

        <DragBox />

        <OrbitControls />
      </Canvas>
    </div>
  );
}
```

---

# 실행 결과

```txt
클릭 가능
hover 가능
드래그 가능
```

한 3D scene 출력.

---

# Event Bubbling이란 무엇인가

HTML처럼:

```txt
이벤트 전파
```

발생합니다.

---

# stopPropagation 사용

```jsx
e.stopPropagation();
```

---

# 왜 필요한가

부모 mesh까지:

```txt
이벤트 전달 방지
```

가능.

---

# pointerMissed란 무엇인가

```txt
아무 것도 클릭 안 했을 때
```

이벤트.

---

# 예시

```jsx
onPointerMissed={() => {
  console.log("빈 공간 클릭");
}}
```

---

# 실무에서 많이 사용하는 interaction

```txt
hover highlight
drag object
click selection
camera orbit
zoom
```

---

# hover highlight

제품 뷰어에서 자주 사용.

예시:

```txt
선택된 제품 강조
```

---

# drag interaction

```txt
3D 에디터
모델 배치
UI 이동
```

등.

---

# 게임에서 interaction

게임 대부분은 결국:

```txt
raycasting 기반
```

입니다.

---

# FPS 게임 예시

```txt
총알 hit 판정
```

도 raycasting 기반.

---

# 실무에서 매우 중요한 개념

웹 3D 핵심은:

```txt
3D 인터랙션
```

입니다.

즉:

```txt
단순 렌더링보다
상호작용이 더 중요
```

한 경우 많음.

---

# Physics와 interaction 관계

나중에 physics 적용 시:

```txt
drag
collision
grab
throw
```

등 가능.

---

# Drei helper들

drei에는:

```txt
DragControls
TransformControls
PivotControls
```

등 제공.

---

# TransformControls란 무엇인가

```txt
Blender 같은 이동/회전/크기 조절 gizmo
```

입니다.

---

# 실무에서 많이 사용

```txt
3D 에디터
맵 에디터
제품 배치 툴
```

등.

---

# Event와 성능

raycasting은 비용이 있습니다.

즉:

```txt
너무 많은 interactive mesh
```

는 비용 증가.

---

# 실무 최적화

보통:

```txt
필요한 객체만 이벤트 연결
```

합니다.

---

# 이번 단계 핵심 정리

```txt
Event = 사용자 상호작용
Raycaster = 3D 클릭 판정 시스템
onClick = 클릭
onPointerOver = hover 시작
onPointerOut = hover 종료
onPointerMove = 마우스 이동
e.point = 3D 충돌 좌표
drag interaction = 실무 핵심
웹 3D 핵심은 interaction
```
