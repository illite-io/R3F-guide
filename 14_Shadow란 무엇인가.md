# Shadow란 무엇인가

Shadow는:

```txt
3D 공간의 그림자
```

입니다.

현실 세계에서 그림자가 존재하듯:

```txt
3D에서도 그림자가 있어야 현실감 증가
```

합니다.

---

# 왜 Shadow가 중요한가

그림자가 없으면:

```txt
물체가 공중에 떠 있는 느낌
```

이 강해집니다.

하지만 그림자가 있으면:

```txt
깊이감
거리감
현실감
```

이 크게 증가합니다.

---

# 이번 단계에서 배우는 것

```txt
shadow
castShadow
receiveShadow
directionalLight shadow
shadow camera
shadow map
shadow bias
PCFSoftShadowMap
```

---

# Three.js 그림자 핵심 구조

Three.js 그림자는:

```txt
빛
그림자 생성 객체
그림자 받는 객체
```

3가지가 모두 필요합니다.

---

# 가장 중요한 이해

그림자는 자동이 아닙니다.

즉:

```txt
명시적으로 활성화 필요
```

합니다.

---

# 1단계 Canvas shadows 활성화

```jsx
<Canvas shadows>
```

---

# 의미

```txt
그림자 시스템 활성화
```

입니다.

---

# 2단계 빛 그림자 활성화

```jsx
<directionalLight castShadow />
```

---

# 의미

```txt
빛이 그림자 생성 가능
```

입니다.

---

# 3단계 그림자 생성 객체

```jsx
<mesh castShadow>
```

---

# 의미

```txt
그림자 생성
```

입니다.

---

# 4단계 그림자 받는 객체

```jsx
<mesh receiveShadow>
```

---

# 의미

```txt
그림자 받기
```

입니다.

---

# 최종 파일 구조

```txt
src/
  App.jsx
  components/
    ShadowScene.jsx
```

---

# ShadowScene 컴포넌트 만들기

## 파일 생성

```txt
src/components/ShadowScene.jsx
```

---

# ShadowScene 전체 코드

## `src/components/ShadowScene.jsx`

```jsx
export default function ShadowScene() {
  return (
    <>
      {/*
        그림자 생성 박스
      */}
      <mesh
        position={[0, 1, 0]}

        /*
          그림자 생성
        */
        castShadow
      >
        <boxGeometry args={[2, 2, 2]} />

        <meshStandardMaterial
          color="orange"
        />
      </mesh>

      {/*
        바닥

        그림자 받기
      */}
      <mesh
        rotation={[-Math.PI / 2, 0, 0]}

        position={[0, -1, 0]}

        /*
          그림자 받기
        */
        receiveShadow
      >
        <planeGeometry args={[20, 20]} />

        <meshStandardMaterial
          color="gray"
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

import ShadowScene
  from "./components/ShadowScene";

export default function App() {
  return (
    <div style={{
      width: "100vw",
      height: "100vh"
    }}>
      <Canvas
        /*
          그림자 시스템 활성화
        */
        shadows

        camera={{
          position: [5, 5, 8],
          fov: 50,
        }}
      >
        {/*
          전체 조명
        */}
        <ambientLight intensity={0.3} />

        {/*
          directionalLight

          그림자 생성 가능
        */}
        <directionalLight
          position={[5, 10, 5]}

          intensity={2}

          /*
            그림자 활성화
          */
          castShadow

          /*
            shadow map 크기
          */
          shadow-mapSize-width={2048}
          shadow-mapSize-height={2048}
        />

        <ShadowScene />

        <OrbitControls />
      </Canvas>
    </div>
  );
}
```

---

# 실행 결과

```txt
박스 아래 바닥에 그림자 생성
```

됩니다.

---

# shadow-mapSize란 무엇인가

```jsx
shadow-mapSize-width={2048}
```

의 의미:

```txt
그림자 texture 해상도
```

입니다.

---

# 해상도가 낮으면

```txt
그림자 깨짐
```

현상 발생.

---

# 해상도가 높으면

```txt
더 선명한 그림자
```

입니다.

---

# 하지만 비용 증가

shadow map은 GPU texture입니다.

즉:

```txt
높은 해상도
=
GPU 메모리 증가
```

합니다.

---

# 실무에서 자주 사용하는 값

```txt
512
1024
2048
4096
```

---

# directionalLight shadow camera란 무엇인가

directionalLight 그림자는 내부적으로:

```txt
별도 카메라
```

를 사용합니다.

---

# 왜 카메라가 필요한가

빛 기준에서:

```txt
장면 depth 계산
```

해야 하기 때문입니다.

---

# shadow-camera 조정 예시

```jsx
shadow-camera-left={-10}
shadow-camera-right={10}
shadow-camera-top={10}
shadow-camera-bottom={-10}
```

---

# 의미

```txt
그림자 계산 영역
```

입니다.

---

# 왜 중요한가

영역이 너무 크면:

```txt
shadow 품질 저하
```

됩니다.

---

# 왜 그런가

같은 shadow map 해상도를:

```txt
더 넓은 영역에 분산
```

하기 때문입니다.

---

# shadow bias란 무엇인가

매우 중요한 실무 옵션입니다.

---

# shadow acne 문제

그림자 계산 시:

```txt
표면에 줄무늬
깜빡임
```

발생 가능.

---

# 해결 방법

```jsx
shadow-bias={-0.0001}
```

---

# 의미

```txt
depth 계산 오차 보정
```

입니다.

---

# 그림자 품질 종류

Three.js는 여러 shadow 알고리즘 지원.

---

# 기본 shadow

```txt
Hard Shadow
```

느낌.

---

# PCFSoftShadowMap이란 무엇인가

```txt
부드러운 그림자
```

입니다.

---

# 설정 예시

```jsx
gl={{
  shadowMap: true,
  shadowMapType: THREE.PCFSoftShadowMap
}}
```

---

# 결과

```txt
더 자연스러운 그림자
```

입니다.

---

# PointLight shadow

pointLight도 그림자 가능.

하지만 비용 큼.

왜냐하면:

```txt
모든 방향 shadow 계산
```

하기 때문입니다.

---

# SpotLight shadow

spotLight shadow는:

```txt
손전등 느낌 그림자
```

입니다.

게임에서 많이 사용.

---

# 실무에서 그림자가 중요한 이유

사람 눈은:

```txt
그림자로 깊이감 인식
```

합니다.

즉:

```txt
shadow 유무 차이 매우 큼
```

니다.

---

# 그림자 비용이 큰 이유

그림자는 내부적으로:

```txt
장면을 한 번 더 렌더링
```

합니다.

즉:

```txt
GPU 비용 큼
```

니다.

---

# 실무 최적화

실무에서는 보통:

```txt
shadow light 개수 제한
shadow map 최적화
baked shadow 사용
```

합니다.

---

# baked shadow란 무엇인가

```txt
미리 계산된 그림자
```

입니다.

---

# 왜 baked shadow 사용

실시간 shadow는:

```txt
비용 매우 큼
```

니다.

그래서 게임에서는 자주:

```txt
정적 그림자 미리 계산
```

합니다.

---

# contact shadow란 무엇인가

```txt
바닥 접촉 그림자
```

입니다.

제품 뷰어에서 자주 사용.

---

# Drei ContactShadows

```jsx
<ContactShadows />
```

사용 가능.

---

# 실무에서 많이 사용하는 그림자 조합

보통:

```txt
directionalLight
+
soft shadow
+
plane receiveShadow
```

조합 많이 사용.

---

# Blender와 shadow 관계

Blender에서도:

```txt
shadow baking
```

을 많이 수행합니다.

---

# 웹 3D 실무 핵심 감각

좋은 3D는 보통:

```txt
좋은 조명
+
좋은 그림자
```

조합입니다.

---

# 실무에서 shadow 사용 주의

모바일에서는 shadow 비용이 큽니다.

즉:

```txt
과도한 shadow 사용 위험
```

합니다.

---

# 게임 엔진도 동일

Unity
Unreal
Three.js

모두:

```txt
shadow 최적화 매우 중요
```

합니다.

---

# 이번 단계 핵심 정리

```txt
Shadow = 그림자
Canvas shadows = 그림자 시스템 활성화
castShadow = 그림자 생성
receiveShadow = 그림자 받기
shadow-mapSize = 그림자 해상도
shadow bias = 그림자 오차 보정
PCFSoftShadowMap = 부드러운 그림자
실시간 shadow는 GPU 비용 큼
```
