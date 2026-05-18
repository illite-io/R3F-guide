# position이란 무엇인가

`position`은:

```txt
3D 물체의 위치
```

입니다.

R3F와 Three.js에서 모든 물체는 기본적으로:

```txt
position
rotation
scale
```

을 가지고 있습니다.

그중 `position`은:

```txt
물체가 어디에 존재하는가
```

를 의미합니다.

---

# 이번 단계에서 배우는 것

```txt
position
3D 좌표
x축
y축
z축
여러 물체 배치
scene 구성
```

---

# 왜 position이 중요한가

3D 세계는 결국:

```txt
좌표의 세계
```

입니다.

즉:

```txt
모든 물체는 위치값을 가진다
```

입니다.

게임에서도:

```txt
플레이어 위치
총알 위치
적 위치
카메라 위치
```

모두 position으로 관리됩니다.

---

# 3D 좌표계 이해하기

Three.js는 기본적으로:

```txt
XYZ 좌표계
```

를 사용합니다.

---

# x축 의미

```txt
좌우 이동
```

---

# y축 의미

```txt
위아래 이동
```

---

# z축 의미

```txt
앞뒤 이동
```

---

# 가장 중요한 이해

Three.js 기본 기준:

```txt
화면 중앙 = [0, 0, 0]
```

입니다.

즉:

```txt
월드 원점(origin)
```

입니다.

---

# position 기본값

물체에 아무 position을 안 주면:

```jsx
<mesh>
```

기본값은:

```txt
[0, 0, 0]
```

입니다.

즉:

```txt
3D 세계 중앙
```

에 생성됩니다.

---

# position 문법

```jsx
position={[x, y, z]}
```

---

# x 이동 예시

```jsx
position={[2, 0, 0]}
```

의 의미:

```txt
오른쪽으로 2 이동
```

입니다.

---

# y 이동 예시

```jsx
position={[0, 2, 0]}
```

의 의미:

```txt
위쪽으로 2 이동
```

입니다.

---

# z 이동 예시

```jsx
position={[0, 0, 2]}
```

의 의미:

```txt
앞쪽으로 2 이동
```

입니다.

---

# 왜 z축이 헷갈리는가

웹 개발자는 보통:

```txt
2D 화면
```

만 사용합니다.

하지만 3D에서는:

```txt
깊이(depth)
```

개념이 추가됩니다.

즉:

```txt
카메라와의 거리
```

개념이 생깁니다.

---

# 여러 박스 배치하기

이번에는:

```txt
여러 위치에 박스 배치
```

를 해봅니다.

---

# 최종 파일 구조

```txt
src/
  App.jsx
  components/
    MultiBox.jsx
```

---

# MultiBox 컴포넌트 만들기

## 파일 생성

```txt
src/components/MultiBox.jsx
```

---

# MultiBox 전체 코드

## `src/components/MultiBox.jsx`

```jsx
export default function MultiBox() {
  return (
    <>
      {/*
        중앙 박스

        position 생략
        기본값 [0, 0, 0]
      */}
      <mesh>
        <boxGeometry args={[1, 1, 1]} />
        <meshStandardMaterial color="orange" />
      </mesh>

      {/*
        오른쪽 박스

        x = 2
      */}
      <mesh position={[2, 0, 0]}>
        <boxGeometry args={[1, 1, 1]} />
        <meshStandardMaterial color="hotpink" />
      </mesh>

      {/*
        왼쪽 박스

        x = -2
      */}
      <mesh position={[-2, 0, 0]}>
        <boxGeometry args={[1, 1, 1]} />
        <meshStandardMaterial color="skyblue" />
      </mesh>

      {/*
        위쪽 박스

        y = 2
      */}
      <mesh position={[0, 2, 0]}>
        <boxGeometry args={[1, 1, 1]} />
        <meshStandardMaterial color="green" />
      </mesh>

      {/*
        아래쪽 박스

        y = -2
      */}
      <mesh position={[0, -2, 0]}>
        <boxGeometry args={[1, 1, 1]} />
        <meshStandardMaterial color="purple" />
      </mesh>
    </>
  );
}
```

---

# Fragment(<>)란 무엇인가

```jsx
<>
```

는 React Fragment입니다.

의미:

```txt
불필요한 div 없이 여러 요소 반환
```

입니다.

왜 사용하는가:

```txt
컴포넌트는 하나만 return 가능
```

하기 때문입니다.

---

# App 컴포넌트 수정

## `src/App.jsx`

```jsx
import { Canvas } from "@react-three/fiber";

import MultiBox from "./components/MultiBox";

export default function App() {
  return (
    <div style={{ width: "100vw", height: "100vh" }}>
      <Canvas
        camera={{
          position: [0, 0, 8],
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
          position={[3, 3, 3]}
          intensity={1}
        />

        {/*
          여러 박스 출력
        */}
        <MultiBox />
      </Canvas>
    </div>
  );
}
```

---

# camera z값을 8로 늘린 이유

이번에는 물체가 많아졌습니다.

즉:

```txt
더 넓게 봐야 함
```

입니다.

그래서:

```jsx
position: [0, 0, 8]
```

로 뒤로 이동시켰습니다.

---

# 실행 결과

```txt
중앙
오른쪽
왼쪽
위쪽
아래쪽

총 5개 박스 출력
```

됩니다.

---

# position 실무 감각

실제 게임에서는:

```txt
맵 전체가 position 기반
```

입니다.

예시:

```txt
건물 위치
NPC 위치
총알 위치
아이템 위치
```

전부 좌표입니다.

---

# position을 가장 많이 사용하는 곳

```txt
캐릭터 이동
카메라 이동
총알 발사
적 생성
UI 위치
파티클 효과
```

---

# position 변경 애니메이션

position은 계속 변경 가능합니다.

예시:

```jsx
meshRef.current.position.x += 0.01;
```

의미:

```txt
오른쪽으로 계속 이동
```

입니다.

---

# position과 useFrame 조합

실무에서는 매우 자주 사용합니다.

예시:

```jsx
useFrame(() => {
  meshRef.current.position.x += 0.01;
});
```

---

# position + Math.sin 패턴

```jsx
useFrame((state) => {
  const time =
    state.clock.elapsedTime;

  meshRef.current.position.y =
    Math.sin(time);
});
```

의미:

```txt
위아래 반복 이동
```

입니다.

---

# 실무에서 중요한 개념

3D 개발은 결국:

```txt
좌표 제어
```

입니다.

그래서 position 이해가 매우 중요합니다.

실제로:

```txt
게임
메타버스
3D 쇼핑몰
3D 지도
건축 뷰어
```

모두 position 기반입니다.

---

# 이번 단계 핵심 정리

```txt
position = 물체 위치
x = 좌우
y = 위아래
z = 앞뒤
[0,0,0] = 월드 중앙
Fragment = 여러 요소 묶기
camera position = 카메라 위치
```
