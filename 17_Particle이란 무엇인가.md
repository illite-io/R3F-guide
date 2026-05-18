# Particle이란 무엇인가

Particle은:

```txt
아주 많은 작은 점/오브젝트를 이용한 효과
```

입니다.

쉽게 말하면:

```txt
불꽃
연기
눈
비
마법
폭발
```

같은 효과입니다.

---

# 왜 Particle이 중요한가

실제 게임과 3D 서비스에서:

```txt
시각적 퀄리티 핵심
```

입니다.

좋은 Particle은:

```txt
몰입감 증가
연출 강화
타격감 증가
```

효과를 만듭니다.

---

# 이번 단계에서 배우는 것

```txt
Points
BufferGeometry
Float32Array
position attribute
particle animation
GPU particle
shader 기반 particle 개념
```

---

# Particle 기본 개념

일반 mesh는:

```txt
하나의 큰 객체
```

입니다.

하지만 Particle은:

```txt
수천 개 작은 점
```

입니다.

---

# 왜 점(points)을 사용하는가

수천 개 mesh를 만들면:

```txt
성능 매우 느림
```

니다.

그래서 GPU 친화적인:

```txt
Points 시스템
```

사용.

---

# Three.js Particle 핵심 구조

보통:

```txt
Points
BufferGeometry
PointsMaterial
```

조합 사용.

---

# Points란 무엇인가

```txt
수많은 점 렌더링 객체
```

입니다.

---

# BufferGeometry란 무엇인가

```txt
GPU용 geometry 데이터
```

입니다.

매우 중요한 성능 구조입니다.

---

# 왜 BufferGeometry를 사용하는가

일반 JS 배열은:

```txt
GPU 비효율적
```

입니다.

BufferGeometry는:

```txt
GPU 메모리 최적화
```

가능.

---

# Float32Array란 무엇인가

```txt
GPU 전송용 숫자 배열
```

입니다.

---

# 왜 Float32Array 사용

GPU는 보통:

```txt
32bit float 기반 계산
```

하기 때문입니다.

---

# Particle position 데이터 구조

예시:

```txt
x y z
x y z
x y z
```

반복.

---

# 예시 배열

```js
[
  0,1,0,
  1,0,0,
  -1,2,1
]
```

---

# 의미

```txt
3개의 particle 좌표
```

입니다.

---

# 최종 파일 구조

```txt
src/
  App.jsx
  components/
    ParticleScene.jsx
```

---

# ParticleScene 컴포넌트 만들기

## 파일 생성

```txt
src/components/ParticleScene.jsx
```

---

# ParticleScene 전체 코드

## `src/components/ParticleScene.jsx`

```jsx
import {
  useMemo,
  useRef
} from "react";

import {
  useFrame
} from "@react-three/fiber";

import * as THREE from "three";

export default function ParticleScene() {
  /*
    particle 개수
  */
  const count = 3000;

  /*
    points 객체 저장
  */
  const pointsRef = useRef();

  /*
    particle 좌표 생성

    useMemo:
    매 렌더링마다
    다시 생성 방지
  */
  const positions = useMemo(() => {
    /*
      x,y,z 필요

      count * 3
    */
    const array =
      new Float32Array(count * 3);

    for (let i = 0; i < count; i++) {
      /*
        x 좌표
      */
      array[i * 3] =
        (Math.random() - 0.5) * 20;

      /*
        y 좌표
      */
      array[i * 3 + 1] =
        (Math.random() - 0.5) * 20;

      /*
        z 좌표
      */
      array[i * 3 + 2] =
        (Math.random() - 0.5) * 20;
    }

    return array;
  }, []);

  /*
    particle animation
  */
  useFrame((state) => {
    const time =
      state.clock.elapsedTime;

    /*
      points 전체 회전
    */
    pointsRef.current.rotation.y =
      time * 0.1;
  });

  return (
    <points ref={pointsRef}>
      <bufferGeometry>
        <bufferAttribute
          /*
            vertex 좌표
          */
          attach="attributes-position"

          /*
            좌표 데이터
          */
          array={positions}

          /*
            x,y,z 3개씩 사용
          */
          itemSize={3}

          /*
            particle 개수
          */
          count={count}
        />
      </bufferGeometry>

      <pointsMaterial
        /*
          particle 색상
        */
        color="hotpink"

        /*
          particle 크기
        */
        size={0.05}

        /*
          거리 기반 크기 조절
        */
        sizeAttenuation

        /*
          depth write 비활성화
        */
        depthWrite={false}
      />
    </points>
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

import ParticleScene
  from "./components/ParticleScene";

export default function App() {
  return (
    <div style={{
      width: "100vw",
      height: "100vh",

      /*
        배경 검정
      */
      background: "black"
    }}>
      <Canvas
        camera={{
          position: [0,0,10],
          fov: 50,
        }}
      >
        <ParticleScene />

        <OrbitControls />
      </Canvas>
    </div>
  );
}
```

---

# 실행 결과

```txt
수천 개 particle이
우주처럼 회전
```

합니다.

---

# useMemo가 중요한 이유

Particle 좌표 생성은 비용 큽니다.

즉:

```txt
렌더링마다 재생성 위험
```

있음.

---

# useMemo 역할

```txt
한 번만 계산
```

입니다.

---

# pointsMaterial이란 무엇인가

```txt
particle 전용 material
```

입니다.

---

# size란 무엇인가

```jsx
size={0.05}
```

의 의미:

```txt
particle 크기
```

입니다.

---

# sizeAttenuation이란 무엇인가

```txt
거리 기반 크기 변화
```

입니다.

멀리 있으면:

```txt
작게 보임
```

니다.

---

# depthWrite={false}란 무엇인가

매우 중요한 Particle 옵션.

---

# 왜 사용하는가

particle은 보통:

```txt
반투명 효과
```

많음.

depth write를 끄면:

```txt
더 자연스러운 blending
```

가능.

---

# BufferAttribute란 무엇인가

GPU에 보내는:

```txt
vertex 데이터
```

입니다.

---

# itemSize 의미

```jsx
itemSize={3}
```

의 의미:

```txt
x,y,z 사용
```

입니다.

---

# count 의미

```jsx
count={count}
```

의 의미:

```txt
particle 개수
```

입니다.

---

# 실무에서 중요한 개념

Particle은 보통:

```txt
GPU 친화적 구조
```

를 사용해야 합니다.

왜냐하면:

```txt
수만~수십만 개 가능
```

하기 때문입니다.

---

# Particle 실무 예시

```txt
눈
비
먼지
폭발
불꽃
레이저
마법
은하수
```

---

# GPU Particle이란 무엇인가

매우 고급 기법입니다.

---

# 일반 particle 문제

CPU로 계산하면:

```txt
수십만 개에서 느려짐
```

니다.

---

# GPU Particle 해결

```txt
Shader에서 계산
```

합니다.

즉:

```txt
GPU 병렬 처리
```

사용.

---

# Shader 기반 Particle

실무에서는 보통:

```txt
vertex shader
fragment shader
```

사용.

---

# ShaderMaterial이란 무엇인가

직접 GPU shader 작성 가능한 material.

---

# 왜 중요

최고급 3D 효과 대부분:

```txt
shader 기반
```

입니다.

---

# Instancing과 차이

Particle은 보통:

```txt
점 기반
```

입니다.

Instancing은:

```txt
mesh 기반 대량 렌더링
```

입니다.

---

# Particle과 Physics

Particle도 물리 적용 가능.

예시:

```txt
폭발 파편
연기 흐름
불꽃 중력
```

---

# additive blending이란 무엇인가

빛나는 particle에서 자주 사용.

---

# 예시

```jsx
blending={THREE.AdditiveBlending}
```

---

# 결과

```txt
빛이 겹칠수록 밝아짐
```

입니다.

---

# 실무에서 많이 사용하는 Particle 패턴

```txt
fire particle
snow particle
magic particle
galaxy particle
smoke particle
```

---

# 게임 엔진도 동일

Unity
Unreal
Three.js

모두:

```txt
Particle 시스템 핵심
```

입니다.

---

# 웹 3D 실무 핵심 감각

좋은 Particle은:

```txt
화면 퀄리티 체감 크게 증가
```

시킵니다.

---

# 실무 최적화

Particle은:

```txt
개수 제한
GPU 사용
texture atlas 사용
```

등 중요.

---

# texture atlas란 무엇인가

```txt
여러 particle 이미지를
한 texture에 합침
```

입니다.

---

# 왜 사용하는가

```txt
draw call 감소
```

가능.

---

# draw call이란 무엇인가

GPU 렌더 요청 횟수.

매우 중요한 성능 개념.

---

# 실무 핵심

웹 3D 성능은 결국:

```txt
draw call
polygon
texture
shader
```

최적화입니다.

---

# 이번 단계 핵심 정리

```txt
Particle = 대량 작은 점 효과
Points = particle 렌더링 객체
BufferGeometry = GPU 최적 geometry
Float32Array = GPU 전송 배열
PointsMaterial = particle material
size = particle 크기
depthWrite = depth 기록 여부
GPU Particle = shader 기반 particle
Particle은 실무 퀄리티 핵심
```
