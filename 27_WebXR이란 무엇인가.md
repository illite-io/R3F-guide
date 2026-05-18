# WebXR이란 무엇인가

WebXR은:

```txt
웹 브라우저에서
VR/AR 실행 가능하게 만드는 API
```

입니다.

쉽게 말하면:

```txt
웹 기반 메타버스/VR/AR 기술
```

입니다.

---

# 왜 WebXR이 중요한가

과거 VR은 보통:

```txt
Unity
Unreal
앱 설치
```

필요했습니다.

하지만 WebXR은:

```txt
브라우저에서 바로 실행 가능
```

합니다.

---

# 이번 단계에서 배우는 것

```txt
WebXR
VR
AR
XR
Immersive Mode
XR Camera
Controllers
Hand Tracking
Teleport
XR Interaction
```

---

# XR이란 무엇인가

XR은:

```txt
Extended Reality
```

입니다.

---

# XR 안에 포함되는 것

```txt
VR
AR
MR
```

입니다.

---

# VR이란 무엇인가

```txt
Virtual Reality
```

입니다.

즉:

```txt
완전 가상 세계
```

입니다.

---

# 대표 예시

```txt
Meta Quest
SteamVR
PSVR
```

---

# AR이란 무엇인가

```txt
Augmented Reality
```

입니다.

즉:

```txt
현실 위에 3D 정보 표시
```

입니다.

---

# 대표 예시

```txt
포켓몬GO
IKEA AR
```

---

# MR이란 무엇인가

```txt
Mixed Reality
```

입니다.

현실과 가상 상호작용 강화.

---

# 왜 WebXR이 미래 중요성 있는가

웹은:

```txt
접근성이 매우 강력
```

합니다.

즉:

```txt
URL만으로 VR 경험 제공 가능
```

.

---

# Three.js와 WebXR

Three.js는 기본적으로:

```txt
WebXR 지원
```

합니다.

---

# R3F에서도 가능

R3F + Drei 조합으로:

```txt
매우 쉽게 XR 개발 가능
```

합니다.

---

# 설치

```bash
npm install @react-three/xr
```

---

# 가장 기본 XR 구조

```jsx
<XR>
  <Controllers />
</XR>
```

---

# XR 컴포넌트란 무엇인가

```txt
XR 세션 시작
```

입니다.

---

# Controllers란 무엇인가

```txt
VR 컨트롤러 출력
```

입니다.

---

# 최종 파일 구조

```txt
src/
  App.jsx
  components/
    XRScene.jsx
```

---

# XRScene 컴포넌트 만들기

## 파일 생성

```txt
src/components/XRScene.jsx
```

---

# XRScene 전체 코드

## `src/components/XRScene.jsx`

```jsx
export default function XRScene() {
  return (
    <>
      {/*
        바닥
      */}
      <mesh
        rotation={[-Math.PI / 2, 0, 0]}
      >
        <planeGeometry args={[50,50]} />

        <meshStandardMaterial
          color="gray"
        />
      </mesh>

      {/*
        중앙 박스
      */}
      <mesh position={[0,1,-3]}>
        <boxGeometry args={[1,1,1]} />

        <meshStandardMaterial
          color="hotpink"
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
  XR,
  Controllers,
  VRButton
} from "@react-three/xr";

import XRScene
  from "./components/XRScene";

export default function App() {
  return (
    <>
      {/*
        VR 진입 버튼
      */}
      <VRButton />

      <div style={{
        width: "100vw",
        height: "100vh"
      }}>
        <Canvas>
          <XR>
            <ambientLight intensity={0.5} />

            <directionalLight
              position={[5,5,5]}
              intensity={2}
            />

            <XRScene />

            {/*
              VR 컨트롤러
            */}
            <Controllers />
          </XR>
        </Canvas>
      </div>
    </>
  );
}
```

---

# 실행 결과

```txt
VR 버튼 생성
```

됩니다.

지원 기기에서는:

```txt
VR 모드 진입 가능
```

.

---

# VRButton이란 무엇인가

```txt
브라우저 XR 진입 버튼
```

입니다.

---

# XR Camera란 무엇인가

VR에서는:

```txt
양쪽 눈 카메라
```

사용.

---

# 왜 중요한가

즉:

```txt
입체 시야 생성
```

가능.

---

# VR 렌더링 특징

일반 렌더링보다:

```txt
2번 렌더링
```

됩니다.

왜냐하면:

```txt
왼쪽 눈
오른쪽 눈
```

각각 필요.

---

# 그래서 성능 중요

VR은 특히:

```txt
고 FPS 매우 중요
```

합니다.

---

# 왜 그런가

낮은 FPS는:

```txt
멀미 발생 가능
```

.

---

# VR 추천 FPS

보통:

```txt
72
90
120 FPS
```

목표.

---

# XR Interaction이란 무엇인가

VR 안에서:

```txt
잡기
클릭
이동
```

등.

---

# Ray Interaction

VR 컨트롤러는 보통:

```txt
레이(pointer)
```

사용.

---

# 왜 사용하는가

멀리 있는 객체도:

```txt
선택 가능
```

하기 때문.

---

# Hand Tracking이란 무엇인가

컨트롤러 없이:

```txt
손 추적
```

입니다.

---

# Meta Quest 지원

최근 VR 기기들은:

```txt
Hand Tracking 지원
```

강화 중.

---

# Teleport란 무엇인가

VR 이동 방식.

---

# 왜 필요한가

일반 이동은:

```txt
VR 멀미 위험
```

있음.

---

# 그래서 사용하는 것

```txt
순간 이동 방식
```

.

---

# AR 모드도 가능

WebXR은:

```txt
AR 세션
```

도 가능.

---

# AR 예시

```txt
현실 바닥에 3D 배치
```

.

---

# 실무 XR 활용 분야

```txt
교육
의료
건축
쇼핑
게임
훈련
시뮬레이션
```

---

# 제품 쇼케이스와 XR

매우 잘 어울림.

---

# 예시

```txt
자동차 VR 체험
건축 VR 투어
```

---

# 당신 관심사와 연결 가능

예시:

```txt
태양광 시스템 VR 시뮬레이션
```

.

---

# 또는

```txt
AI 데이터 공간 시각화
```

도 가능.

---

# Spatial UI란 무엇인가

```txt
3D 공간 UI
```

입니다.

---

# 기존 웹 UI 차이

기존 웹:

```txt
2D 화면
```

---

# XR UI

```txt
공간 안 UI
```

.

---

# 실무 XR 핵심 문제

```txt
UX 설계
```

입니다.

---

# 왜 어려운가

2D UX와:

```txt
완전히 다름
```

.

---

# VR에서 중요한 것

```txt
시선
거리감
손 위치
멀미
```

.

---

# VR 멀미 원인

```txt
시각 이동
몸 움직임 불일치
```

.

---

# 그래서 중요한 것

```txt
부드러운 카메라
고 FPS
안정적인 이동
```

.

---

# XR에서 Audio 중요

3D 오디오는:

```txt
몰입감 크게 증가
```

.

---

# Spatial Audio란 무엇인가

```txt
위치 기반 사운드
```

입니다.

---

# WebXR와 미래

미래 웹은:

```txt
2D + 3D + XR
```

융합 가능성 큼.

---

# Apple Vision Pro 영향

최근:

```txt
Spatial Computing
```

개념 급부상.

---

# Spatial Computing이란 무엇인가

```txt
공간 자체를 컴퓨팅 UI화
```

입니다.

---

# 왜 중요한가

미래 UI 방향 가능성 있음.

---

# R3F가 강한 이유

R3F는:

```txt
React 기반 XR 개발 가능
```

.

---

# 프론트엔드 개발자 장점

기존 React 경험 활용 가능.

---

# WebXR 현재 현실

아직은:

```txt
대중화 초기 단계
```

.

---

# 하지만 중요한 이유

초기 분야는:

```txt
희소성 높음
```

.

---

# 앞으로 중요 가능성 높은 것

```txt
XR UI
Spatial UX
3D Interaction
```

.

---

# 실무 XR 프로젝트 핵심

```txt
UX
성능
인터랙션
```

입니다.

---

# 특히 성능 중요

VR은:

```txt
FPS 떨어지면 매우 위험
```

.

---

# 추천 XR 학습 흐름

```txt
R3F
→ Shader
→ Physics
→ Interaction
→ WebXR
```

---

# XR + AI 미래 방향

매우 중요 가능성 있음.

---

# 예시

```txt
AI 공간 비서
3D AI 데이터 공간
Spatial AI
```

.

---

# 결국 중요한 것

WebXR은 단순 기술이 아니라:

```txt
미래 인터페이스 가능성
```

중 하나.

---

# 이번 단계 핵심 정리

```txt
WebXR = 웹 기반 VR/AR API
XR = VR + AR + MR
R3F로 XR 개발 가능
VR은 고 FPS 매우 중요
XR 핵심은 Interaction + UX
Teleport는 VR 멀미 감소 기술
Spatial UI 중요성 증가 가능성
미래는 2D + 3D + XR 융합 가능성
