# Postprocessing이란 무엇인가

Postprocessing은:

```txt
최종 화면에 추가 효과 적용
```

입니다.

쉽게 말하면:

```txt
카메라 필터 효과
```

같은 개념입니다.

---

# 왜 Postprocessing이 중요한가

현대 게임과 3D 서비스 대부분은:

```txt
후처리 효과 사용
```

합니다.

왜냐하면:

```txt
화면 퀄리티 크게 증가
```

하기 때문입니다.

---

# Postprocessing 대표 효과

```txt
Bloom
Blur
Glitch
Depth Of Field
Noise
Vignette
Chromatic Aberration
```

---

# 이번 단계에서 배우는 것

```txt
EffectComposer
RenderPass
Bloom
DepthOfField
Noise
Vignette
Glitch
ChromaticAberration
```

---

# 가장 중요한 이해

Postprocessing은:

```txt
scene 렌더링 완료 후
추가 GPU 처리
```

입니다.

즉:

```txt
최종 화면을 다시 가공
```

합니다.

---

# 왜 "후처리"인가

순서:

```txt
1. scene 렌더링
2. 화면 texture 생성
3. texture 후처리
```

입니다.

---

# 영화와 비슷한 개념

영화에서도:

```txt
촬영 후 색보정
```

합니다.

3D도 비슷합니다.

---

# 설치하기

```bash
npm install @react-three/postprocessing
```

---

# 내부적으로 사용하는 것

```txt
postprocessing 라이브러리
```

기반.

---

# 가장 기본 구조

보통:

```txt
EffectComposer
+
효과들
```

조합.

---

# EffectComposer란 무엇인가

```txt
후처리 관리자
```

입니다.

즉:

```txt
효과들을 연결하는 시스템
```

입니다.

---

# Bloom이란 무엇인가

매우 유명한 후처리 효과.

---

# Bloom 의미

```txt
빛 번짐 효과
```

입니다.

---

# 어디에 많이 사용하는가

```txt
사이버펑크
네온
마법
에너지
레이저
```

등.

---

# Bloom 핵심 느낌

밝은 영역이:

```txt
부드럽게 퍼짐
```

니다.

---

# 최종 파일 구조

```txt
src/
  App.jsx
  components/
    BloomScene.jsx
```

---

# BloomScene 컴포넌트 만들기

## 파일 생성

```txt
src/components/BloomScene.jsx
```

---

# BloomScene 전체 코드

## `src/components/BloomScene.jsx`

```jsx
export default function BloomScene() {
  return (
    <>
      {/*
        emissive sphere

        bloom 대상
      */}
      <mesh>
        <sphereGeometry
          args={[2,64,64]}
        />

        <meshStandardMaterial
          color="black"

          emissive="hotpink"

          emissiveIntensity={5}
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

import {
  EffectComposer,
  Bloom
} from "@react-three/postprocessing";

import BloomScene
  from "./components/BloomScene";

export default function App() {
  return (
    <div style={{
      width: "100vw",
      height: "100vh",
      background: "black"
    }}>
      <Canvas
        camera={{
          position: [0,0,8],
          fov: 50,
        }}
      >
        <ambientLight intensity={0.5} />

        <BloomScene />

        {/*
          후처리 시작
        */}
        <EffectComposer>
          <Bloom
            /*
              bloom 강도
            */
            intensity={2}

            /*
              bloom 반경
            */
            radius={1}

            /*
              threshold 이상 밝기만 bloom
            */
            luminanceThreshold={0.2}
          />
        </EffectComposer>

        <OrbitControls />
      </Canvas>
    </div>
  );
}
```

---

# 실행 결과

```txt
빛이 퍼지는 sphere 출력
```

됩니다.

---

# intensity란 무엇인가

```txt
Bloom 강도
```

입니다.

---

# radius란 무엇인가

```txt
Bloom 퍼짐 범위
```

입니다.

---

# luminanceThreshold란 무엇인가

```txt
특정 밝기 이상만 bloom 적용
```

입니다.

---

# threshold가 중요한 이유

전체 화면에 bloom 적용하면:

```txt
너무 뿌옇게 됨
```

니다.

즉:

```txt
밝은 부분만 bloom
```

보통 사용.

---

# emissive와 bloom 관계

Bloom은 보통:

```txt
밝은 영역
```

에 반응합니다.

그래서:

```txt
emissive 조합
```

많이 사용.

---

# DepthOfField란 무엇인가

```txt
카메라 초점 효과
```

입니다.

쉽게 말하면:

```txt
배경 흐림
```

입니다.

---

# 영화 느낌 효과

대표적인:

```txt
시네마틱 효과
```

입니다.

---

# 사용 예시

```jsx
<DepthOfField
  focusDistance={0}
  focalLength={0.02}
  bokehScale={2}
/>
```

---

# focusDistance란 무엇인가

```txt
초점 거리
```

입니다.

---

# bokeh란 무엇인가

```txt
흐림 모양 효과
```

입니다.

---

# Noise란 무엇인가

```txt
필름 grain 효과
```

입니다.

---

# 왜 사용하는가

너무 깨끗한 화면보다:

```txt
약간 noise 추가
```

시 더 자연스럽게 느껴짐.

---

# Noise 예시

```jsx
<Noise opacity={0.03} />
```

---

# Vignette란 무엇인가

```txt
화면 가장자리 어둡게
```

입니다.

---

# 어디에 사용하는가

```txt
집중감 증가
영화 느낌
```

효과.

---

# Vignette 예시

```jsx
<Vignette
  offset={0.1}
  darkness={1.2}
/>
```

---

# ChromaticAberration란 무엇인가

```txt
색수차 효과
```

입니다.

---

# 느낌

```txt
RGB 분리
```

처럼 보임.

---

# 어디에 사용하는가

```txt
사이버펑크
글리치
SF 연출
```

---

# Glitch란 무엇인가

```txt
화면 깨짐 효과
```

입니다.

---

# 사용 예시

```jsx
<Glitch />
```

---

# 실무에서 많이 사용하는 조합

```txt
Bloom
+
Vignette
+
Noise
```

조합 매우 많음.

---

# UnrealBloomPass란 무엇인가

Three.js 기본 bloom 구현체.

---

# 왜 Unreal인가

Unreal Engine 스타일 bloom 구현.

---

# Postprocessing 내부 구조

대부분:

```txt
Shader 기반
```

입니다.

즉:

```txt
화면 texture를
shader로 다시 처리
```

합니다.

---

# 왜 GPU 비용이 있는가

후처리는:

```txt
추가 렌더링 단계
```

입니다.

즉:

```txt
GPU 사용량 증가
```

합니다.

---

# 실무 최적화

보통:

```txt
효과 최소화
해상도 조절
모바일 제한
```

등 중요.

---

# 모바일에서 주의할 효과

특히:

```txt
Bloom
DOF
SSAO
Motion Blur
```

비용 큼.

---

# SSAO란 무엇인가

```txt
Ambient Occlusion 후처리
```

입니다.

쉽게 말하면:

```txt
구석 그림자 강화
```

효과.

---

# Motion Blur란 무엇인가

```txt
움직임 잔상 효과
```

입니다.

---

# ToneMapping이란 무엇인가

매우 중요한 렌더링 개념.

---

# 의미

```txt
HDR → 화면 색상 변환
```

입니다.

---

# 왜 중요한가

현대 PBR 렌더링은:

```txt
HDR lighting
```

사용합니다.

---

# ToneMapping 종류

```txt
ACESFilmic
Reinhard
Linear
```

등.

---

# ACESFilmicToneMapping

현재 가장 많이 사용하는 tone mapping 중 하나.

영화 느낌 색감 제공.

---

# 실무에서 후처리가 중요한 이유

좋은 후처리는:

```txt
같은 scene도
훨씬 고급스럽게 보이게 함
```

니다.

---

# 게임 엔진도 동일

Unity
Unreal
Three.js

모두:

```txt
후처리 시스템 핵심
```

입니다.

---

# AAA 게임 특징

대부분:

```txt
강력한 후처리 사용
```

합니다.

---

# 웹 3D 실무 핵심 감각

좋은 웹 3D는 보통:

```txt
lighting
shader
postprocessing
```

조합입니다.

---

# 실무에서 자주 사용하는 효과

```txt
Bloom
Color Grading
Vignette
DOF
Fog
```

---

# Fog란 무엇인가

```txt
안개 효과
```

입니다.

거리감 표현에 매우 중요.

---

# 이번 단계 핵심 정리

```txt
Postprocessing = 최종 화면 후처리
EffectComposer = 후처리 관리자
Bloom = 빛 번짐
DOF = 배경 흐림
Noise = 필름 grain
Vignette = 가장자리 어둡게
Glitch = 화면 깨짐
후처리는 shader 기반
현대 3D 퀄리티 핵심 요소
```
