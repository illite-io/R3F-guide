# Material이란 무엇인가

`material`은:

```txt
3D 물체 표면 재질
```

입니다.

쉽게 말하면:

```txt
물체가 어떻게 보일 것인가
```

를 결정합니다.

예시:

```txt
플라스틱
금속
유리
빛나는 표면
무광 표면
```

모두 material로 표현합니다.

---

# 이번 단계에서 배우는 것

```txt
meshBasicMaterial
meshStandardMaterial
meshPhysicalMaterial
wireframe
roughness
metalness
transparent
opacity
emissive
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
물체 모양
```

---

# material 역할

```txt
표면 표현
```

---

# 가장 중요한 이해

같은 geometry라도:

```txt
material에 따라 완전히 다른 느낌
```

이 됩니다.

예시:

```txt
같은 구체
=
플라스틱 공
금속 공
유리 공
에너지 구체
```

가능합니다.

---

# meshBasicMaterial이란 무엇인가

```jsx
<meshBasicMaterial />
```

의 특징:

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

# meshBasicMaterial 사용 예시

```jsx
<meshBasicMaterial color="red" />
```

---

# 언제 사용하는가

```txt
UI
디버그
아이콘
미니맵
간단한 오브젝트
```

---

# meshStandardMaterial이란 무엇인가

```jsx
<meshStandardMaterial />
```

의 특징:

```txt
실제 조명 계산 사용
```

입니다.

즉:

```txt
현실적인 재질 표현 가능
```

합니다.

---

# 가장 많이 사용하는 material

실무에서 가장 많이 사용하는 material 중 하나입니다.

왜냐하면:

```txt
성능과 품질 균형 좋음
```

입니다.

---

# roughness란 무엇인가

```jsx
roughness={1}
```

의 의미:

```txt
거친 표면
```

입니다.

---

# roughness가 낮으면

```jsx
roughness={0}
```

결과:

```txt
매끈한 표면
```

입니다.

---

# metalness란 무엇인가

```jsx
metalness={1}
```

의 의미:

```txt
금속 느낌 증가
```

입니다.

---

# metalness가 낮으면

```jsx
metalness={0}
```

결과:

```txt
플라스틱 느낌
```

입니다.

---

# meshPhysicalMaterial이란 무엇인가

```jsx
<meshPhysicalMaterial />
```

의 특징:

```txt
더 현실적인 재질
```

입니다.

예시:

```txt
유리
투명 플라스틱
물
보석
```

표현 가능.

---

# meshPhysicalMaterial 특징

```txt
투명도
굴절
반사
clearcoat
transmission
```

등 고급 기능 지원.

---

# wireframe이란 무엇인가

```jsx
wireframe
```

옵션은:

```txt
선만 출력
```

입니다.

---

# wireframe 예시

```jsx
<meshBasicMaterial wireframe />
```

결과:

```txt
철사 구조처럼 보임
```

입니다.

---

# transparent란 무엇인가

```jsx
transparent
```

는:

```txt
투명도 활성화
```

입니다.

---

# opacity란 무엇인가

```jsx
opacity={0.5}
```

의 의미:

```txt
반투명
```

입니다.

---

# emissive란 무엇인가

```jsx
emissive="blue"
```

의 의미:

```txt
스스로 빛나는 색
```

입니다.

---

# emissiveIntensity란 무엇인가

```jsx
emissiveIntensity={2}
```

의 의미:

```txt
빛 강도 증가
```

입니다.

---

# 최종 파일 구조

```txt
src/
  App.jsx
  components/
    MaterialShowcase.jsx
```

---

# MaterialShowcase 컴포넌트 만들기

## 파일 생성

```txt
src/components/MaterialShowcase.jsx
```

---

# MaterialShowcase 전체 코드

## `src/components/MaterialShowcase.jsx`

```jsx
export default function MaterialShowcase() {
  return (
    <>
      {/*
        Basic Material

        조명 영향 없음
      */}
      <mesh position={[-6, 2, 0]}>
        <sphereGeometry args={[1, 32, 32]} />

        <meshBasicMaterial color="red" />
      </mesh>

      {/*
        Standard Material

        roughness 높음
      */}
      <mesh position={[-2, 2, 0]}>
        <sphereGeometry args={[1, 32, 32]} />

        <meshStandardMaterial
          color="orange"
          roughness={1}
          metalness={0}
        />
      </mesh>

      {/*
        Standard Material

        금속 느낌
      */}
      <mesh position={[2, 2, 0]}>
        <sphereGeometry args={[1, 32, 32]} />

        <meshStandardMaterial
          color="silver"
          roughness={0.2}
          metalness={1}
        />
      </mesh>

      {/*
        Physical Material

        유리 느낌
      */}
      <mesh position={[6, 2, 0]}>
        <sphereGeometry args={[1, 32, 32]} />

        <meshPhysicalMaterial
          color="skyblue"
          transparent
          opacity={0.5}
          roughness={0}
          transmission={1}
        />
      </mesh>

      {/*
        Wireframe
      */}
      <mesh position={[-3, -3, 0]}>
        <torusGeometry
          args={[1.2, 0.4, 16, 100]}
        />

        <meshBasicMaterial
          color="hotpink"
          wireframe
        />
      </mesh>

      {/*
        Emissive
      */}
      <mesh position={[3, -3, 0]}>
        <sphereGeometry args={[1, 32, 32]} />

        <meshStandardMaterial
          color="black"
          emissive="blue"
          emissiveIntensity={3}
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
import { Canvas } from "@react-three/fiber";

import MaterialShowcase
  from "./components/MaterialShowcase";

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
          intensity={2}
        />

        {/*
          Material 예제들
        */}
        <MaterialShowcase />
      </Canvas>
    </div>
  );
}
```

---

# 실행 결과

```txt
플라스틱
금속
유리
와이어프레임
빛나는 구체
```

등 다양한 재질 출력.

---

# roughness 실무 감각

## roughness 높음

```txt
거친 표면
빛 반사 약함
```

예시:

```txt
콘크리트
흙
돌
```

---

# roughness 낮음

```txt
매끈한 표면
빛 반사 강함
```

예시:

```txt
유리
광택 플라스틱
광택 금속
```

---

# metalness 실무 감각

## metalness = 0

```txt
비금속
```

예시:

```txt
플라스틱
나무
고무
```

---

# metalness = 1

```txt
금속
```

예시:

```txt
철
알루미늄
금
은
```

---

# transmission이란 무엇인가

```jsx
transmission={1}
```

의 의미:

```txt
빛 투과
```

입니다.

즉:

```txt
유리 느낌
```

생성 가능.

---

# emissive가 중요한 이유

게임에서는 자주:

```txt
빛나는 효과
```

를 사용합니다.

예시:

```txt
에너지 코어
레이저
사이버펑크 네온
마법 효과
```

---

# 실무에서 material이 중요한 이유

실제로:

```txt
geometry보다 material이
퀄리티 체감에 더 큰 영향
```

주는 경우가 많습니다.

---

# PBR이란 무엇인가

`meshStandardMaterial`
`meshPhysicalMaterial`

은 보통:

```txt
PBR 기반 재질
```

입니다.

---

# PBR이란 무엇인가

PBR은:

```txt
Physically Based Rendering
```

입니다.

즉:

```txt
현실 기반 조명 계산
```

입니다.

---

# 왜 PBR이 중요한가

현대 3D 대부분은:

```txt
PBR 기반
```

입니다.

예시:

```txt
게임 엔진
Blender
Unreal
Unity
웹 3D
```

---

# 실무에서 가장 많이 사용하는 material

보통:

```txt
meshStandardMaterial
```

을 가장 많이 사용합니다.

왜냐하면:

```txt
품질
성능
호환성
```

균형이 좋기 때문입니다.

---

# material과 texture 관계

실무에서는 보통:

```txt
material + texture
```

조합으로 사용합니다.

즉:

```txt
material = 재질 성질
texture = 표면 이미지
```

입니다.

---

# 다음 texture 단계에서 배우게 될 것

```txt
이미지 맵핑
UV
normal map
roughness map
metalness map
```

등.

---

# 이번 단계 핵심 정리

```txt
material = 표면 재질
meshBasicMaterial = 조명 영향 없음
meshStandardMaterial = 현실적인 재질
meshPhysicalMaterial = 고급 현실 재질
roughness = 거칠기
metalness = 금속 느낌
transparent = 투명 활성화
opacity = 투명도
emissive = 자체 발광
PBR = 현실 기반 렌더링
```
