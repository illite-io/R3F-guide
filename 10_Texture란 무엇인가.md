# Texture란 무엇인가

`Texture`는:

```txt
3D 물체 표면에 입히는 이미지
```

입니다.

쉽게 말하면:

```txt
3D 물체의 피부
```

같은 개념입니다.

---

# 왜 Texture가 중요한가

geometry만 있으면:

```txt
단순한 형태
```

만 존재합니다.

하지만 texture를 사용하면:

```txt
나무
벽돌
금속
천
피부
```

같은 현실적인 표현이 가능합니다.

즉:

```txt
3D 퀄리티 핵심 요소
```

중 하나입니다.

---

# 이번 단계에서 배우는 것

```txt
Texture
useTexture
map
normalMap
roughnessMap
metalnessMap
UV
repeat
wrap
```

---

# Texture의 가장 기본 개념

예를 들어:

```txt
구체 geometry
```

는 그냥 공 모양입니다.

여기에:

```txt
축구공 이미지
```

를 입히면:

```txt
축구공
```

처럼 보입니다.

---

# material + texture 관계

실무에서는 보통:

```txt
material = 재질 특성
texture = 표면 이미지
```

조합입니다.

---

# 가장 기본 texture 사용

```jsx
<meshStandardMaterial map={texture} />
```

---

# map이란 무엇인가

```txt
기본 색상 texture
```

입니다.

즉:

```txt
실제 표면 이미지
```

입니다.

---

# useTexture란 무엇인가

R3F에서 texture를 쉽게 불러오는 Hook입니다.

```jsx
const texture =
  useTexture("/textures/wood.jpg");
```

---

# drei 설치 필요

```bash
npm install @react-three/drei
```

---

# texture 파일 구조

## public 폴더 생성

```txt
public/
  textures/
    wood.jpg
    brick.jpg
```

---

# 왜 public 폴더를 사용하는가

Three.js texture는 보통:

```txt
브라우저 URL 기반 로딩
```

입니다.

그래서:

```txt
public 폴더
```

를 자주 사용합니다.

---

# UV란 무엇인가

매우 중요한 개념입니다.

UV는:

```txt
2D 이미지를
3D 표면에 어떻게 펼칠 것인가
```

입니다.

---

# 왜 UV가 필요한가

3D 모델은:

```txt
입체
```

입니다.

하지만 texture는:

```txt
평면 이미지
```

입니다.

즉:

```txt
이미지를 어디에 붙일지
```

정보가 필요합니다.

그게 UV입니다.

---

# 쉽게 비유하면

```txt
지구본
```

을 생각하면 됩니다.

지구는 입체입니다.

하지만 세계지도는 평면입니다.

즉:

```txt
입체를 평면으로 펼치는 작업
```

이 UV입니다.

---

# 최종 파일 구조

```txt
public/
  textures/
    wood.jpg

src/
  App.jsx
  components/
    TextureBox.jsx
```

---

# TextureBox 컴포넌트 만들기

## 파일 생성

```txt
src/components/TextureBox.jsx
```

---

# TextureBox 전체 코드

## `src/components/TextureBox.jsx`

```jsx
/*
  useTexture 가져오기
*/
import { useTexture }
  from "@react-three/drei";

export default function TextureBox() {
  /*
    texture 로딩

    public 폴더 기준
  */
  const woodTexture =
    useTexture("/textures/wood.jpg");

  return (
    <>
      {/*
        texture 적용 박스
      */}
      <mesh position={[0, 0, 0]}>
        <boxGeometry args={[3, 3, 3]} />

        <meshStandardMaterial
          /*
            map:
            기본 texture
          */
          map={woodTexture}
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

import TextureBox
  from "./components/TextureBox";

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
          position={[5, 5, 5]}
          intensity={2}
        />

        <TextureBox />
      </Canvas>
    </div>
  );
}
```

---

# 실행 결과

```txt
나무 texture가 입혀진 박스 출력
```

됩니다.

---

# texture repeat란 무엇인가

texture 반복 기능입니다.

---

# repeat 사용 예시

```jsx
texture.repeat.set(2,2);
```

의 의미:

```txt
가로 2번 반복
세로 2번 반복
```

입니다.

---

# wrapS / wrapT란 무엇인가

texture 반복 활성화 설정입니다.

---

# repeat 전체 예시

```jsx
import * as THREE from "three";

texture.wrapS =
  THREE.RepeatWrapping;

texture.wrapT =
  THREE.RepeatWrapping;

texture.repeat.set(2,2);
```

---

# 결과

```txt
texture가 타일처럼 반복
```

됩니다.

---

# normalMap이란 무엇인가

매우 중요한 texture입니다.

```txt
표면 굴곡 정보
```

입니다.

---

# normalMap 역할

실제 geometry를 늘리지 않고:

```txt
빛 계산만 변경
```

해서:

```txt
울퉁불퉁한 느낌
```

을 만듭니다.

---

# 왜 중요한가

geometry를 실제로 늘리면:

```txt
polygon 증가
성능 비용 증가
```

합니다.

그래서 normalMap으로:

```txt
가짜 입체감
```

을 만듭니다.

---

# normalMap 사용 예시

```jsx
<meshStandardMaterial
  map={colorTexture}
  normalMap={normalTexture}
/>
```

---

# roughnessMap이란 무엇인가

```txt
거칠기 정보 texture
```

입니다.

부분별로:

```txt
거친 영역
매끈한 영역
```

을 표현 가능합니다.

---

# metalnessMap이란 무엇인가

```txt
금속 정보 texture
```

입니다.

부분별로:

```txt
금속
비금속
```

표현 가능.

---

# 실무에서 많이 사용하는 texture 종류

```txt
BaseColor(Map)
NormalMap
RoughnessMap
MetalnessMap
AOMap
HeightMap
EmissiveMap
```

---

# AOMap이란 무엇인가

```txt
Ambient Occlusion
```

입니다.

쉽게 말하면:

```txt
구석 그림자
```

강화 texture입니다.

---

# HeightMap이란 무엇인가

```txt
높이 정보
```

입니다.

실제 surface displacement에 사용됩니다.

---

# EmissiveMap이란 무엇인가

```txt
빛나는 부분 정보
```

입니다.

예시:

```txt
사이버펑크 네온
우주선 라이트
기계 LED
```

---

# texture 최적화가 중요한 이유

texture는 GPU 메모리를 많이 사용합니다.

즉:

```txt
고해상도 texture
=
GPU 비용 증가
```

입니다.

---

# 실무 최적화

실무에서는 보통:

```txt
1024
2048
4096
```

같은 크기를 사용합니다.

---

# texture 압축

실무에서는:

```txt
KTX2
Basis
WebP
AVIF
```

압축을 사용합니다.

왜냐하면:

```txt
로딩 속도
GPU 메모리
```

절약 가능하기 때문입니다.

---

# texture와 Blender 관계

Blender에서 UV를 만든 후:

```txt
texture baking
```

을 수행합니다.

그 결과를 Three.js에서 사용합니다.

---

# glTF와 texture

실무에서는 보통:

```txt
glTF/GLB 내부에
texture 포함
```

합니다.

즉:

```txt
모델 + texture 같이 로딩
```

합니다.

---

# texture가 3D 퀄리티 핵심인 이유

실제로:

```txt
geometry보다 texture가
체감 퀄리티 영향이 더 큼
```

경우가 많습니다.

---

# 실무에서 중요한 감각

좋은 3D 결과물은 보통:

```txt
좋은 texture
좋은 lighting
좋은 material
```

조합입니다.

---

# 이번 단계 핵심 정리

```txt
Texture = 표면 이미지
map = 기본 texture
UV = 이미지 펼침 좌표
useTexture = texture 로딩 Hook
repeat = texture 반복
normalMap = 가짜 입체감
roughnessMap = 거칠기 정보
metalnessMap = 금속 정보
texture 최적화는 실무 핵심
```
