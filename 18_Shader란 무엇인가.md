# Shader란 무엇인가

Shader는:

```txt
GPU에서 실행되는 프로그램
```

입니다.

쉽게 말하면:

```txt
그래픽 전용 코드
```

입니다.

---

# 왜 Shader가 중요한가

현대 3D 그래픽 대부분은:

```txt
Shader 기반
```

입니다.

예시:

```txt
물 효과
불 효과
네온 효과
홀로그램
파티클
후처리
```

등.

즉:

```txt
최고급 3D 표현 핵심
```

입니다.

---

# 이번 단계에서 배우는 것

```txt
Shader
GLSL
vertex shader
fragment shader
ShaderMaterial
uniform
varying
UV
time animation
```

---

# Shader의 가장 중요한 이해

일반 JavaScript는:

```txt
CPU 실행
```

입니다.

Shader는:

```txt
GPU 실행
```

입니다.

---

# 왜 GPU를 사용하는가

GPU는:

```txt
수천 개 병렬 계산
```

에 특화되어 있습니다.

즉:

```txt
그래픽 계산 매우 빠름
```

니다.

---

# Shader 종류

보통 크게:

```txt
Vertex Shader
Fragment Shader
```

2가지 사용.

---

# Vertex Shader란 무엇인가

```txt
정점(vertex) 처리
```

입니다.

즉:

```txt
위치 변형
애니메이션
wave 효과
```

등 처리.

---

# Fragment Shader란 무엇인가

```txt
픽셀 색상 처리
```

입니다.

즉:

```txt
색상
빛
그라데이션
발광
```

등 처리.

---

# 가장 중요한 이해

Vertex Shader:

```txt
모양 변경
```

---

# Fragment Shader

```txt
표면 색상 변경
```

입니다.

---

# GLSL이란 무엇인가

Shader 언어입니다.

---

# GLSL 의미

```txt
OpenGL Shading Language
```

입니다.

---

# JavaScript와 완전히 다름

예시:

```glsl
vec3 color = vec3(1.0,0.0,0.0);
```

---

# vec3란 무엇인가

```txt
3개 float 벡터
```

입니다.

---

# vec3 예시

```txt
x,y,z
r,g,b
```

등 표현.

---

# float 숫자 표현

GLSL에서는:

```txt
1 → 불가능
1.0 → 가능
```

입니다.

---

# ShaderMaterial이란 무엇인가

직접 shader 작성 가능한 material.

---

# 최종 파일 구조

```txt
src/
  App.jsx
  components/
    ShaderSphere.jsx
```

---

# ShaderSphere 컴포넌트 만들기

## 파일 생성

```txt
src/components/ShaderSphere.jsx
```

---

# ShaderSphere 전체 코드

## `src/components/ShaderSphere.jsx`

```jsx
import {
  useRef
} from "react";

import {
  useFrame
} from "@react-three/fiber";

import * as THREE from "three";

export default function ShaderSphere() {
  /*
    material 저장
  */
  const materialRef = useRef();

  /*
    매 프레임 time 증가
  */
  useFrame((state) => {
    materialRef.current.uniforms.uTime.value =
      state.clock.elapsedTime;
  });

  return (
    <mesh>
      <sphereGeometry
        args={[2,64,64]}
      />

      <shaderMaterial
        ref={materialRef}

        /*
          uniforms:
          shader 변수 전달
        */
        uniforms={{
          uTime: { value: 0 },
        }}

        /*
          Vertex Shader
        */
        vertexShader={`
          uniform float uTime;

          varying vec2 vUv;

          void main() {

            /*
              UV 전달
            */
            vUv = uv;

            /*
              position 복사
            */
            vec3 pos = position;

            /*
              wave animation
            */
            pos.y +=
              sin(pos.x * 5.0 + uTime)
              * 0.2;

            /*
              최종 위치 계산
            */
            gl_Position =
              projectionMatrix *
              modelViewMatrix *
              vec4(pos,1.0);
          }
        `}

        /*
          Fragment Shader
        */
        fragmentShader={`
          uniform float uTime;

          varying vec2 vUv;

          void main() {

            /*
              UV 기반 색상
            */
            vec3 color =
              vec3(
                vUv.x,
                vUv.y,
                abs(sin(uTime))
              );

            /*
              최종 픽셀 색상
            */
            gl_FragColor =
              vec4(color,1.0);
          }
        `}
      />
    </mesh>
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

import ShaderSphere
  from "./components/ShaderSphere";

export default function App() {
  return (
    <div style={{
      width: "100vw",
      height: "100vh",
      background: "black"
    }}>
      <Canvas
        camera={{
          position: [0,0,6],
          fov: 50,
        }}
      >
        <ShaderSphere />

        <OrbitControls />
      </Canvas>
    </div>
  );
}
```

---

# 실행 결과

```txt
물결처럼 움직이는
컬러 sphere 출력
```

됩니다.

---

# uniforms란 무엇인가

Shader에 전달하는:

```txt
외부 변수
```

입니다.

---

# 왜 필요한가

Shader 내부는:

```txt
외부 JS 접근 불가
```

입니다.

즉:

```txt
값 전달 통로 필요
```

합니다.

---

# uTime 의미

```txt
시간값 전달
```

입니다.

---

# 왜 animation 가능한가

매 프레임:

```txt
uTime 값 변경
```

하기 때문입니다.

---

# varying이란 무엇인가

```txt
Vertex → Fragment 데이터 전달
```

입니다.

---

# vUv란 무엇인가

```txt
UV 좌표 전달
```

입니다.

---

# UV 다시 이해

UV는:

```txt
2D texture 좌표
```

입니다.

범위:

```txt
0~1
```

입니다.

---

# projectionMatrix란 무엇인가

```txt
카메라 투영 계산
```

입니다.

---

# modelViewMatrix란 무엇인가

```txt
모델 + 카메라 변환
```

입니다.

---

# gl_Position이란 무엇인가

매우 중요한 GLSL 변수.

---

# 의미

```txt
최종 vertex 위치
```

입니다.

---

# gl_FragColor란 무엇인가

```txt
최종 픽셀 색상
```

입니다.

---

# Shader animation 핵심

Shader animation은 보통:

```txt
time uniform
```

기반입니다.

---

# 왜 Shader가 빠른가

GPU는:

```txt
병렬 처리 특화
```

입니다.

즉:

```txt
수천~수만 vertex 동시 계산
```

가능.

---

# 일반 JS animation 문제

CPU 기반 계산은:

```txt
많아지면 느려짐
```

니다.

---

# Shader 기반 해결

```txt
GPU 직접 계산
```

합니다.

---

# Shader 실무 예시

```txt
물결
용암
불꽃
홀로그램
네온
왜곡
글리치
사이버펑크
```

---

# Noise란 무엇인가

Shader에서 매우 중요한 개념.

---

# Noise 의미

```txt
랜덤 패턴 생성
```

입니다.

---

# 어디에 사용하는가

```txt
구름
불
연기
자연 지형
```

등.

---

# Perlin Noise란 무엇인가

대표적인 noise 알고리즘.

---

# Shader와 Particle 관계

최고급 particle은 보통:

```txt
Shader 기반
```

입니다.

---

# Postprocessing과 Shader 관계

후처리 효과도 결국:

```txt
Shader
```

입니다.

---

# 후처리 예시

```txt
Bloom
Blur
Glitch
Chromatic Aberration
```

---

# ShaderMaterial vs RawShaderMaterial

## ShaderMaterial

Three.js 기본 기능 포함.

---

# RawShaderMaterial

완전 순수 GLSL 작성.

---

# 실무에서는 ShaderMaterial 많이 사용

왜냐하면:

```txt
편의 기능 제공
```

하기 때문입니다.

---

# Shader 디버깅 어려운 이유

GPU 코드라:

```txt
에러 추적 어려움
```

니다.

---

# Shader 학습 핵심

Shader는 결국:

```txt
수학 + 그래픽
```

입니다.

---

# 특히 중요한 수학

```txt
sin
cos
noise
vector
matrix
```

---

# Shader와 게임 엔진

Unity
Unreal
Three.js

모두 핵심은:

```txt
Shader 시스템
```

입니다.

---

# 현대 그래픽 핵심

현대 AAA 게임 대부분:

```txt
Shader 퀄리티
```

가 핵심.

---

# 웹 3D 실무 핵심 감각

고급 웹 3D는 결국:

```txt
Shader 활용 능력
```

차이 큼.

---

# GLSL에서 자주 사용하는 타입

```txt
float
vec2
vec3
vec4
mat4
```

---

# vec4란 무엇인가

```txt
RGBA
```

같은 4개 값 표현.

---

# Shader 공부 순서 추천

```txt
color shader
UV shader
time animation
noise
lighting
postprocessing
particle shader
```

---

# 이번 단계 핵심 정리

```txt
Shader = GPU 프로그램
GLSL = Shader 언어
Vertex Shader = 위치 계산
Fragment Shader = 색상 계산
uniform = 외부 변수 전달
varying = shader 간 데이터 전달
uTime = 시간값
Shader는 현대 그래픽 핵심
고급 3D 대부분 shader 기반
```
