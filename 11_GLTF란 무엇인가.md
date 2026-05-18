# GLTF란 무엇인가

`glTF`는:

```txt
3D 모델 파일 포맷
```

입니다.

쉽게 말하면:

```txt
3D 세계의 JPG/PNG 같은 표준 포맷
```

입니다.

현재 웹 3D에서 가장 많이 사용하는 모델 포맷 중 하나입니다.

---

# 왜 glTF가 중요한가

실무에서는 보통:

```txt
코드로 geometry 직접 생성
```

보다:

```txt
Blender 등에서 모델 제작
```

후 가져오는 경우가 훨씬 많습니다.

즉:

```txt
실제 실무 핵심
```

입니다.

---

# 이번 단계에서 배우는 것

```txt
glTF
GLB
useGLTF
모델 로딩
scene
primitive
Blender 연동
모델 구조
```

---

# glTF와 GLB 차이

## glTF

```txt
JSON 기반
```

입니다.

보통:

```txt
모델
texture
binary
```

파일이 나뉩니다.

---

# GLB

```txt
모든 데이터를 하나로 합침
```

입니다.

즉:

```txt
모델 + texture + animation
```

이 하나의 파일에 들어갑니다.

---

# 실무에서는 보통 GLB 사용

왜냐하면:

```txt
파일 관리 편함
로딩 단순
```

하기 때문입니다.

---

# Blender와 glTF

Blender에서:

```txt
File
→ Export
→ glTF 2.0
```

으로 내보냅니다.

---

# export 추천 설정

```txt
Format:
GLB
```

추천.

---

# 모델 파일 위치

## public 폴더 사용

```txt
public/
  models/
    robot.glb
```

---

# 왜 public 폴더를 사용하는가

Three.js 모델 로딩은:

```txt
브라우저 URL 기반
```

입니다.

즉:

```txt
/models/robot.glb
```

처럼 접근 가능해야 합니다.

---

# useGLTF란 무엇인가

R3F에서 glTF 모델을 쉽게 로딩하는 Hook입니다.

---

# drei 설치 필요

```bash
npm install @react-three/drei
```

---

# useGLTF 기본 사용

```jsx
const model =
  useGLTF("/models/robot.glb");
```

---

# model 내부 구조

useGLTF 결과에는 보통:

```txt
scene
nodes
materials
animations
```

등이 들어 있습니다.

---

# scene이란 무엇인가

```txt
모델 전체 구조
```

입니다.

즉:

```txt
Blender 계층 구조 전체
```

가 들어 있습니다.

---

# primitive란 무엇인가

R3F에서:

```txt
기존 Three.js 객체 출력
```

할 때 사용합니다.

---

# primitive 사용 예시

```jsx
<primitive object={scene} />
```

의 의미:

```txt
Three.js scene 객체 출력
```

입니다.

---

# 최종 파일 구조

```txt
public/
  models/
    robot.glb

src/
  App.jsx
  components/
    RobotModel.jsx
```

---

# RobotModel 컴포넌트 만들기

## 파일 생성

```txt
src/components/RobotModel.jsx
```

---

# RobotModel 전체 코드

## `src/components/RobotModel.jsx`

```jsx
/*
  useGLTF 가져오기
*/
import { useGLTF }
  from "@react-three/drei";

export default function RobotModel() {
  /*
    GLB 모델 로딩
  */
  const model =
    useGLTF("/models/robot.glb");

  return (
    /*
      primitive:
      기존 Three.js 객체 출력
    */
    <primitive
      object={model.scene}

      /*
        크기 조절
      */
      scale={2}

      /*
        위치 이동
      */
      position={[0, -2, 0]}
    />
  );
}
```

---

# App 컴포넌트 수정

## `src/App.jsx`

```jsx
import { Canvas } from "@react-three/fiber";

import {
  OrbitControls
} from "@react-three/drei";

import RobotModel
  from "./components/RobotModel";

export default function App() {
  return (
    <div style={{ width: "100vw", height: "100vh" }}>
      <Canvas
        camera={{
          position: [0, 2, 8],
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
          모델 출력
        */}
        <RobotModel />

        {/*
          카메라 조작
        */}
        <OrbitControls />
      </Canvas>
    </div>
  );
}
```

---

# 실행 결과

```txt
Blender에서 만든 3D 모델 출력
```

됩니다.

---

# 왜 primitive를 사용하는가

R3F의 JSX 요소가 아니라:

```txt
이미 존재하는 Three.js 객체
```

를 출력해야 하기 때문입니다.

즉:

```txt
scene 객체 직접 출력
```

입니다.

---

# useGLTF 내부 동작

내부적으로는:

```txt
GLTFLoader 사용
```

합니다.

즉:

```txt
Three.js GLTFLoader 래핑
```

입니다.

---

# nodes란 무엇인가

모델 내부 개별 mesh 정보입니다.

예시:

```txt
머리
몸통
바퀴
무기
```

등.

---

# materials란 무엇인가

모델 내부 material 정보입니다.

즉:

```txt
Blender 재질
```

입니다.

---

# animations란 무엇인가

모델 animation 데이터입니다.

예시:

```txt
걷기
달리기
공격
점프
```

등.

---

# 모델 최적화가 중요한 이유

3D 모델은 매우 무거울 수 있습니다.

즉:

```txt
polygon 증가
texture 증가
GPU 비용 증가
```

합니다.

---

# polygon 최적화

실무에서는:

```txt
Low Poly
LOD
Mesh Compression
```

등 사용.

---

# LOD란 무엇인가

```txt
거리별 모델 단순화
```

입니다.

멀리 있는 모델은:

```txt
polygon 감소
```

시킵니다.

---

# Draco Compression이란 무엇인가

glTF 모델 압축 기술입니다.

효과:

```txt
파일 크기 대폭 감소
```

---

# gltfjsx란 무엇인가

매우 중요한 실무 도구입니다.

---

# gltfjsx 역할

GLB 모델을:

```txt
React 컴포넌트 코드
```

로 변환합니다.

---

# 설치

```bash
npm install -g gltfjsx
```

---

# 사용 예시

```bash
gltfjsx robot.glb
```

---

# 결과

```txt
자동 JSX 컴포넌트 생성
```

됩니다.

---

# 왜 gltfjsx가 중요한가

primitive 방식은:

```txt
전체 모델 통째 출력
```

입니다.

하지만 gltfjsx는:

```txt
mesh 단위 접근 가능
```

합니다.

즉:

```txt
개별 파츠 수정 가능
```

합니다.

---

# 예시

```jsx
<nodes.Head />
<nodes.Body />
```

등 가능.

---

# 실무에서 gltfjsx 거의 필수인 이유

왜냐하면:

```txt
애니메이션
상호작용
재질 변경
파츠 변경
```

등을 해야 하기 때문입니다.

---

# useGLTF.preload란 무엇인가

```jsx
useGLTF.preload("/models/robot.glb");
```

의 의미:

```txt
미리 로딩
```

입니다.

---

# preload가 중요한 이유

모델은 용량이 큽니다.

즉:

```txt
처음 등장 시 끊김 가능
```

합니다.

그래서 미리 로딩합니다.

---

# 실무에서 매우 중요한 개념

웹 3D 실무 대부분은:

```txt
모델 로딩
```

입니다.

즉:

```txt
Blender
→ glTF/GLB
→ Three.js/R3F
```

파이프라인이 핵심입니다.

---

# Blender에서 중요한 작업

```txt
모델링
UV
Texture
Rigging
Animation
Bake
Export
```

입니다.

---

# 웹 3D 실무 핵심 흐름

```txt
Blender 제작
→ GLB export
→ R3F 로딩
→ 상호작용 추가
→ 최적화
```

입니다.

---

# 이번 단계 핵심 정리

```txt
glTF = 3D 표준 포맷
GLB = 모든 데이터 포함 단일 파일
useGLTF = 모델 로딩 Hook
primitive = 기존 Three.js 객체 출력
scene = 모델 전체 구조
nodes = 개별 mesh
materials = 모델 재질
animations = 모델 애니메이션
gltfjsx = 모델을 React 컴포넌트화
실무 핵심은 Blender → GLB → R3F 흐름
```
