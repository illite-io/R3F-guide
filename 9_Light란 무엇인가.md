# Light란 무엇인가

`Light`는:

```txt
3D 공간의 빛
```

입니다.

현실 세계에서 빛이 없으면 물체가 보이지 않듯이:

```txt
3D 공간도 조명이 매우 중요
```

합니다.

---

# 왜 Light가 중요한가

3D 품질은 대부분:

```txt
조명 품질
```

에 크게 영향을 받습니다.

같은 모델이라도:

```txt
조명에 따라
완전히 다른 분위기
```

가 됩니다.

---

# 이번 단계에서 배우는 것

```txt
ambientLight
directionalLight
pointLight
spotLight
hemisphereLight
shadow
castShadow
receiveShadow
light intensity
light color
```

---

# 가장 중요한 이해

Material 중:

```txt
meshStandardMaterial
meshPhysicalMaterial
```

은:

```txt
빛 영향을 받음
```

니다.

즉:

```txt
조명이 없으면 거의 안 보임
```

상태가 됩니다.

---

# meshBasicMaterial은 예외

```jsx
<meshBasicMaterial />
```

은:

```txt
조명 영향 안 받음
```

입니다.

즉:

```txt
항상 같은 밝기
```

입니다.

---

# ambientLight란 무엇인가

```jsx
<ambientLight />
```

의 의미:

```txt
전체 공간에 퍼지는 기본 빛
```

입니다.

쉽게 말하면:

```txt
방 전체의 은은한 조명
```

같은 개념입니다.

---

# ambientLight 특징

```txt
그림자 없음
방향 없음
전체 공간 밝힘
```

---

# intensity란 무엇인가

```jsx
intensity={1}
```

은:

```txt
빛 강도
```

입니다.

---

# intensity 높을수록

```txt
더 밝음
```

입니다.

---

# directionalLight란 무엇인가

```jsx
<directionalLight />
```

의 의미:

```txt
특정 방향에서 비추는 빛
```

입니다.

쉽게 말하면:

```txt
태양빛
```

같은 개념입니다.

---

# directionalLight 특징

```txt
방향 존재
멀리서 평행하게 비춤
그림자 가능
```

---

# directionalLight position 의미

```jsx
position={[5,5,5]}
```

의 의미:

```txt
오른쪽
위쪽
앞쪽
```

에서 빛을 비춘다는 뜻입니다.

---

# pointLight란 무엇인가

```jsx
<pointLight />
```

의 의미:

```txt
한 점에서 사방으로 퍼지는 빛
```

입니다.

쉽게 말하면:

```txt
전구
```

같은 개념입니다.

---

# pointLight 특징

```txt
모든 방향으로 빛 퍼짐
거리 기반 감쇠
현실적인 조명
```

---

# spotLight란 무엇인가

```jsx
<spotLight />
```

의 의미:

```txt
특정 방향 원뿔 형태 빛
```

입니다.

쉽게 말하면:

```txt
손전등
무대 조명
```

입니다.

---

# hemisphereLight란 무엇인가

```jsx
<hemisphereLight />
```

의 의미:

```txt
하늘 + 바닥 조명
```

입니다.

---

# hemisphereLight 특징

```txt
위쪽 색상
아래쪽 색상
```

을 따로 지정 가능합니다.

예시:

```txt
하늘색
땅색
```

조합.

---

# 최종 파일 구조

```txt
src/
  App.jsx
  components/
    LightShowcase.jsx
```

---

# LightShowcase 컴포넌트 만들기

## 파일 생성

```txt
src/components/LightShowcase.jsx
```

---

# LightShowcase 전체 코드

## `src/components/LightShowcase.jsx`

```jsx
export default function LightShowcase() {
  return (
    <>
      {/*
        Ambient Light 영역
      */}
      <mesh position={[-6, 2, 0]}>
        <sphereGeometry args={[1, 32, 32]} />

        <meshStandardMaterial color="orange" />
      </mesh>

      {/*
        Directional Light 영역
      */}
      <mesh position={[-2, 2, 0]}>
        <sphereGeometry args={[1, 32, 32]} />

        <meshStandardMaterial color="skyblue" />
      </mesh>

      {/*
        Point Light 영역
      */}
      <mesh position={[2, 2, 0]}>
        <sphereGeometry args={[1, 32, 32]} />

        <meshStandardMaterial color="hotpink" />
      </mesh>

      {/*
        Spot Light 영역
      */}
      <mesh position={[6, 2, 0]}>
        <sphereGeometry args={[1, 32, 32]} />

        <meshStandardMaterial color="green" />
      </mesh>

      {/*
        바닥
      */}
      <mesh
        position={[0, -2, 0]}
        rotation={[-Math.PI / 2, 0, 0]}
      >
        <planeGeometry args={[20, 20]} />

        <meshStandardMaterial color="gray" />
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

import LightShowcase
  from "./components/LightShowcase";

export default function App() {
  return (
    <div style={{ width: "100vw", height: "100vh" }}>
      <Canvas
        shadows
        camera={{
          position: [0, 3, 12],
          fov: 50,
        }}
      >
        {/*
          Ambient Light

          전체 기본 밝기
        */}
        <ambientLight intensity={0.2} />

        {/*
          Directional Light

          태양빛 느낌
        */}
        <directionalLight
          position={[-5, 5, 5]}
          intensity={2}
        />

        {/*
          Point Light

          전구 느낌
        */}
        <pointLight
          position={[2, 5, 2]}
          intensity={30}
          color="hotpink"
        />

        {/*
          Spot Light

          손전등 느낌
        */}
        <spotLight
          position={[6, 8, 5]}
          angle={0.3}
          intensity={50}
          color="green"
        />

        {/*
          Hemisphere Light

          하늘/바닥 조명
        */}
        <hemisphereLight
          skyColor="skyblue"
          groundColor="orange"
          intensity={1}
        />

        <LightShowcase />
      </Canvas>
    </div>
  );
}
```

---

# angle이란 무엇인가

spotLight의:

```jsx
angle={0.3}
```

의 의미:

```txt
빛 퍼지는 각도
```

입니다.

---

# angle이 작으면

```txt
좁은 손전등
```

입니다.

---

# angle이 크면

```txt
넓은 조명
```

입니다.

---

# color란 무엇인가

```jsx
color="hotpink"
```

의 의미:

```txt
빛 색상
```

입니다.

즉:

```txt
조명 자체 색
```

입니다.

---

# 그림자란 무엇인가

3D 현실감을 크게 만드는 요소 중 하나입니다.

Three.js 그림자는:

```txt
빛
그림자 생성 객체
그림자 받는 객체
```

3가지가 모두 필요합니다.

---

# Canvas shadows

```jsx
<Canvas shadows>
```

의 의미:

```txt
그림자 시스템 활성화
```

입니다.

---

# castShadow란 무엇인가

```jsx
castShadow
```

의 의미:

```txt
그림자 생성
```

입니다.

---

# receiveShadow란 무엇인가

```jsx
receiveShadow
```

의 의미:

```txt
그림자 받기
```

입니다.

---

# 그림자 적용 예시

```jsx
<mesh castShadow>
```

의 의미:

```txt
그림자 생성
```

---

# 바닥 그림자 받기

```jsx
<mesh receiveShadow>
```

의 의미:

```txt
그림자 받기
```

입니다.

---

# 실무에서 중요한 이해

조명은 단순히:

```txt
밝기
```

가 아닙니다.

실제로는:

```txt
분위기
깊이감
현실감
연출
```

을 결정합니다.

---

# 게임에서 조명 예시

```txt
공포게임:
어두운 조명

사이버펑크:
네온 조명

판타지:
부드러운 조명
```

---

# 조명이 성능에 미치는 영향

조명은 GPU 비용이 큽니다.

특히:

```txt
shadow
spotLight
pointLight
```

는 비용이 높습니다.

---

# 실무 최적화

실무에서는 보통:

```txt
light 개수 제한
shadow 최소화
baked lighting 사용
```

등 최적화를 합니다.

---

# baked lighting이란 무엇인가

```txt
미리 계산된 조명
```

입니다.

게임에서 매우 많이 사용합니다.

---

# 왜 baked lighting을 사용하는가

실시간 조명은:

```txt
GPU 비용 매우 큼
```

니다.

그래서:

```txt
미리 계산된 그림자/빛
```

를 texture로 저장합니다.

---

# Three.js와 Blender 관계

Blender에서도:

```txt
조명 세팅
```

을 합니다.

실무에서는:

```txt
Blender에서 baked light 생성
→ Three.js에서 사용
```

패턴이 많습니다.

---

# 실무에서 가장 많이 쓰는 조합

보통:

```txt
ambientLight
+
directionalLight
```

조합을 많이 사용합니다.

왜냐하면:

```txt
성능과 퀄리티 균형 좋음
```

입니다.

---

# 이번 단계 핵심 정리

```txt
Light = 3D 공간 빛
ambientLight = 전체 조명
directionalLight = 태양빛
pointLight = 전구
spotLight = 손전등
hemisphereLight = 하늘/바닥 조명
intensity = 빛 강도
color = 빛 색상
shadow = 그림자
castShadow = 그림자 생성
receiveShadow = 그림자 받기
```
