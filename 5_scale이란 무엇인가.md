# scale이란 무엇인가

`scale`은:

```txt
3D 물체의 크기
```

입니다.

Three.js와 R3F의 모든 mesh는 기본적으로:

```txt
position
rotation
scale
```

3가지 핵심 속성을 가집니다.

그중 `scale`은:

```txt
물체를 얼마나 확대/축소할 것인가
```

를 의미합니다.

---

# 이번 단계에서 배우는 것

```txt
scale
x축 크기
y축 크기
z축 크기
비율 확대
늘리기
찌그러뜨리기
```

---

# 왜 scale이 중요한가

3D 개발에서는:

```txt
같은 모델을 다양한 크기로 사용
```

하는 경우가 매우 많습니다.

예시:

```txt
작은 나무
큰 나무
작은 캐릭터
거대한 보스
```

즉:

```txt
geometry를 다시 만들지 않고
크기만 변경
```

합니다.

---

# scale 기본 개념

scale 기본값은:

```txt
[1, 1, 1]
```

입니다.

의미:

```txt
원본 크기
```

입니다.

---

# scale 문법

```jsx
scale={[x, y, z]}
```

---

# scale 값 의미

## x

```txt
가로 크기
```

---

## y

```txt
세로 크기
```

---

## z

```txt
깊이 크기
```

---

# scale={2} 의미

```jsx
<mesh scale={2}>
```

의 의미:

```txt
전체 크기를 2배 확대
```

입니다.

즉 내부적으로:

```txt
[2, 2, 2]
```

와 동일합니다.

---

# scale={[2,1,1]} 의미

```jsx
scale={[2, 1, 1]}
```

의 의미:

```txt
가로만 2배 확대
```

입니다.

---

# scale={[1,2,1]} 의미

```jsx
scale={[1, 2, 1]}
```

의 의미:

```txt
세로만 2배 확대
```

입니다.

---

# scale={[1,1,2]} 의미

```jsx
scale={[1, 1, 2]}
```

의 의미:

```txt
깊이만 2배 확대
```

입니다.

---

# 최종 파일 구조

```txt
src/
  App.jsx
  components/
    ScaleBox.jsx
```

---

# ScaleBox 컴포넌트 만들기

## 파일 생성

```txt
src/components/ScaleBox.jsx
```

---

# ScaleBox 전체 코드

## `src/components/ScaleBox.jsx`

```jsx
export default function ScaleBox() {
  return (
    <>
      {/*
        기본 크기 박스

        scale 생략
        기본값 [1,1,1]
      */}
      <mesh position={[-4, 0, 0]}>
        <boxGeometry args={[1, 1, 1]} />
        <meshStandardMaterial color="orange" />
      </mesh>

      {/*
        전체 2배 확대

        scale={2}
      */}
      <mesh position={[-1, 0, 0]} scale={2}>
        <boxGeometry args={[1, 1, 1]} />
        <meshStandardMaterial color="hotpink" />
      </mesh>

      {/*
        x축만 확대

        가로로 길어짐
      */}
      <mesh
        position={[3, 0, 0]}
        scale={[3, 1, 1]}
      >
        <boxGeometry args={[1, 1, 1]} />
        <meshStandardMaterial color="skyblue" />
      </mesh>

      {/*
        y축만 확대

        세로로 길어짐
      */}
      <mesh
        position={[7, 0, 0]}
        scale={[1, 3, 1]}
      >
        <boxGeometry args={[1, 1, 1]} />
        <meshStandardMaterial color="green" />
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

import ScaleBox from "./components/ScaleBox";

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
          scale 예제 박스들
        */}
        <ScaleBox />
      </Canvas>
    </div>
  );
}
```

---

# camera z값을 15로 늘린 이유

이번에는 박스들이:

```txt
좌우로 넓게 배치
```

됩니다.

그래서 카메라를 뒤로 이동시켜야 전체가 보입니다.

즉:

```jsx
position: [0, 0, 15]
```

는:

```txt
카메라를 뒤로 이동
```

시킨 것입니다.

---

# geometry 크기와 scale 차이

많이 헷갈리는 부분입니다.

---

# geometry 크기 변경

```jsx
<boxGeometry args={[3,1,1]} />
```

의 의미:

```txt
실제 geometry 자체를 크게 생성
```

입니다.

---

# scale 변경

```jsx
scale={[3,1,1]}
```

의 의미:

```txt
생성된 물체를 확대
```

입니다.

---

# 실무에서는 보통 어떻게 사용하는가

실무에서는 대부분:

```txt
geometry는 기본 크기 유지
scale로 조절
```

합니다.

왜냐하면:

```txt
재사용성이 좋아짐
```

니다.

---

# scale과 부모-자식 관계

Three.js는 계층 구조를 가집니다.

즉:

```txt
부모 scale 영향
```

을 자식도 받습니다.

예시:

```jsx
<group scale={2}>
  <mesh />
</group>
```

의 의미:

```txt
group 내부 전체가 2배 확대
```

입니다.

---

# scale 애니메이션

scale도 실시간 변경 가능합니다.

예시:

```jsx
meshRef.current.scale.x += 0.01;
```

의 의미:

```txt
가로가 계속 커짐
```

입니다.

---

# useFrame과 scale 조합

실무에서 자주 사용하는 패턴입니다.

```jsx
useFrame((state) => {
  const time =
    state.clock.elapsedTime;

  const size =
    Math.sin(time) * 0.5 + 1.5;

  meshRef.current.scale.set(
    size,
    size,
    size
  );
});
```

---

# scale.set()이란 무엇인가

```jsx
meshRef.current.scale.set(x,y,z)
```

는:

```txt
한 번에 scale 설정
```

입니다.

---

# Math.sin(time) 패턴 의미

```txt
작아졌다 커졌다 반복
```

입니다.

즉:

```txt
펄스 효과
호버 효과
에너지 효과
```

를 만들 때 많이 사용합니다.

---

# 실무에서 scale이 많이 사용되는 곳

```txt
버튼 호버 효과
캐릭터 성장 효과
폭발 효과
UI 애니메이션
선택 강조 효과
```

---

# position + rotation + scale

Three.js 핵심 3대 속성입니다.

```txt
position = 위치
rotation = 회전
scale = 크기
```

3D 개발 대부분은 결국:

```txt
이 3개를 계속 제어
```

하는 작업입니다.

---

# 이번 단계 핵심 정리

```txt
scale = 물체 크기
scale={2} = 전체 2배 확대
scale={[x,y,z]} = 축별 크기 조절
geometry 변경 ≠ scale 변경
scale도 애니메이션 가능
position/rotation/scale은 Three.js 핵심 속성
```
