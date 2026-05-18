# Performance란 무엇인가

Performance는:

```txt
3D 렌더링 성능 최적화
```

입니다.

쉽게 말하면:

```txt
더 부드럽고 빠르게 동작하게 만드는 기술
```

입니다.

---

# 왜 Performance가 중요한가

웹 3D는:

```txt
GPU
CPU
메모리
```

를 매우 많이 사용합니다.

최적화를 안 하면:

```txt
버벅임
발열
배터리 소모
프레임 드랍
```

발생합니다.

---

# 이번 단계에서 배우는 것

```txt
FPS
draw call
instancing
LOD
memoization
frustum culling
texture optimization
geometry optimization
shader optimization
```

---

# 가장 중요한 이해

3D 최적화는 결국:

```txt
GPU 작업 줄이기
```

입니다.

---

# FPS란 무엇인가

FPS는:

```txt
Frames Per Second
```

입니다.

즉:

```txt
1초에 몇 장면 렌더링하는가
```

입니다.

---

# 일반적인 목표

```txt
60 FPS
```

입니다.

---

# 왜 60FPS인가

대부분 모니터가:

```txt
60Hz
```

이기 때문입니다.

---

# FPS가 낮으면

```txt
끊겨 보임
```

니다.

---

# Draw Call이란 무엇인가

매우 중요한 성능 개념.

---

# Draw Call 의미

```txt
GPU에게 렌더링 요청하는 횟수
```

입니다.

---

# 왜 중요한가

draw call이 많으면:

```txt
CPU 부담 증가
GPU 명령 증가
```

합니다.

---

# 실무 핵심 감각

보통:

```txt
draw call 줄이기
```

가 핵심 최적화.

---

# 가장 나쁜 예시

```txt
10000개의 mesh
```

입니다.

---

# 왜 위험한가

mesh 하나당:

```txt
draw call 증가 가능
```

하기 때문입니다.

---

# Instancing이란 무엇인가

매우 중요한 최적화 기술.

---

# Instancing 의미

```txt
같은 geometry/material를
한 번에 대량 렌더링
```

입니다.

---

# 왜 빠른가

GPU는:

```txt
동일 객체 반복 렌더링
```

에 강함.

---

# InstancedMesh 예시

## `src/components/InstancedBoxes.jsx`

```jsx
import {
  useRef,
  useEffect
} from "react";

import * as THREE from "three";

export default function InstancedBoxes() {
  /*
    instanced mesh 저장
  */
  const meshRef = useRef();

  useEffect(() => {
    /*
      임시 object

      transform 계산용
    */
    const dummy =
      new THREE.Object3D();

    for (let i = 0; i < 1000; i++) {

      /*
        랜덤 위치
      */
      dummy.position.set(
        (Math.random() - 0.5) * 20,
        (Math.random() - 0.5) * 20,
        (Math.random() - 0.5) * 20
      );

      dummy.updateMatrix();

      /*
        instance matrix 적용
      */
      meshRef.current.setMatrixAt(
        i,
        dummy.matrix
      );
    }

    meshRef.current.instanceMatrix.needsUpdate =
      true;
  }, []);

  return (
    <instancedMesh
      ref={meshRef}

      /*
        개수
      */
      args={[null, null, 1000]}
    >
      <boxGeometry args={[0.3,0.3,0.3]} />

      <meshStandardMaterial
        color="hotpink"
      />
    </instancedMesh>
  );
}
```

---

# 실행 결과

```txt
1000개 박스 렌더링
```

됩니다.

---

# 왜 Instancing이 중요한가

일반 mesh 1000개보다:

```txt
훨씬 빠름
```

니다.

---

# LOD란 무엇인가

```txt
Level Of Detail
```

입니다.

---

# 의미

거리별로:

```txt
다른 모델 사용
```

입니다.

---

# 예시

가까운 거리:

```txt
고퀄리티 모델
```

---

# 먼 거리

```txt
저퀄리티 모델
```

---

# 왜 중요한가

멀리 있는 모델까지:

```txt
고 polygon 불필요
```

하기 때문입니다.

---

# Frustum Culling이란 무엇인가

```txt
카메라 밖 객체 렌더링 제거
```

입니다.

---

# 왜 중요한가

안 보이는 것은:

```txt
렌더링할 필요 없음
```

니다.

---

# Three.js 기본 지원

기본적으로:

```txt
frustum culling 자동 수행
```

합니다.

---

# Geometry 최적화

매우 중요한 실무 개념.

---

# polygon 줄이기

polygon이 많으면:

```txt
vertex 계산 증가
```

합니다.

---

# 실무 핵심

가능하면:

```txt
낮은 polygon 유지
```

중요.

---

# Texture 최적화

Texture는 GPU 메모리를 많이 사용.

---

# 위험한 texture

```txt
4096 texture 여러 장
```

은 매우 무거움.

---

# 실무 texture 크기

보통:

```txt
512
1024
2048
```

많이 사용.

---

# Texture 압축

실무에서는:

```txt
KTX2
Basis
WebP
```

등 사용.

---

# Shader 최적화

Shader는 GPU 코드입니다.

---

# 위험한 Shader

```txt
복잡한 loop
복잡한 lighting
과도한 noise
```

는 GPU 비용 큼.

---

# useMemo가 중요한 이유

3D 계산은 비쌉니다.

즉:

```txt
불필요한 재계산 위험
```

있음.

---

# useMemo 역할

```txt
값 재사용
```

입니다.

---

# useCallback도 중요

함수 재생성 방지.

---

# React re-render 문제

R3F도 React 기반이라:

```txt
과도한 state 변경
```

은 위험.

---

# 실무 핵심

animation은 보통:

```txt
ref 기반
```

으로 처리.

---

# state animation 위험

```txt
매 프레임 re-render
```

발생 가능.

---

# useFrame + ref 추천

```txt
GPU 친화적
```

입니다.

---

# Shadow 최적화

Shadow는 비용 큼.

---

# 왜 비용 큰가

scene을:

```txt
추가 렌더링
```

하기 때문.

---

# 실무 shadow 최적화

```txt
shadow light 최소화
mapSize 제한
baked shadow 사용
```

---

# Postprocessing 최적화

후처리도 GPU 비용 큼.

---

# 특히 위험한 효과

```txt
DOF
Bloom
SSAO
Motion Blur
```

---

# Mobile 최적화

모바일 GPU는 약함.

즉:

```txt
최적화 매우 중요
```

합니다.

---

# 실무 모바일 전략

```txt
polygon 감소
shadow 제한
texture 감소
postprocessing 제한
```

---

# DPR이란 무엇인가

```txt
Device Pixel Ratio
```

입니다.

---

# DPR 높으면

```txt
화질 증가
```

하지만:

```txt
GPU 비용 증가
```

합니다.

---

# Canvas dpr 설정

```jsx
<Canvas dpr={[1,2]}>
```

---

# 의미

```txt
최소 1
최대 2
```

입니다.

---

# AdaptiveDpr란 무엇인가

drei 성능 최적화 helper.

---

# 의미

FPS 낮아지면:

```txt
자동 해상도 감소
```

입니다.

---

# AdaptiveDpr 예시

```jsx
<AdaptiveDpr pixelated />
```

---

# Suspense가 중요한 이유

모델 로딩 시:

```txt
렌더링 block 방지
```

가능.

---

# preload 중요

```txt
미리 리소스 로딩
```

입니다.

---

# useGLTF.preload 예시

```jsx
useGLTF.preload("/robot.glb");
```

---

# Draw Call 줄이는 대표 방법

```txt
Instancing
Merge Geometry
Texture Atlas
```

---

# Texture Atlas란 무엇인가

```txt
여러 이미지를
하나 texture에 합침
```

입니다.

---

# 왜 중요한가

material 변경 감소.

즉:

```txt
draw call 감소
```

가능.

---

# Merge Geometry란 무엇인가

```txt
geometry 여러 개 합치기
```

입니다.

---

# 왜 중요한가

mesh 수 감소.

---

# Stats란 무엇인가

FPS 확인 도구.

---

# Drei Stats 사용

```jsx
<Stats />
```

---

# 결과

```txt
FPS
메모리
draw call
```

등 확인 가능.

---

# Spector.js란 무엇인가

WebGL 디버깅 도구.

---

# 확인 가능한 것

```txt
draw call
shader
texture
GPU 상태
```

등.

---

# 실무에서 가장 중요한 성능 감각

3D 성능은 결국:

```txt
draw call
polygon
texture
shader
shadow
postprocessing
```

균형입니다.

---

# 가장 위험한 패턴

```txt
고 polygon
고해상도 texture
과도한 shadow
과도한 bloom
많은 transparent 객체
```

---

# 왜 transparent가 비싼가

depth sorting 필요.

즉:

```txt
추가 계산 발생
```

합니다.

---

# 게임 엔진도 동일

Unity
Unreal
Three.js

모두 핵심은:

```txt
최적화
```

입니다.

---

# 웹 3D 실무 핵심 감각

좋은 개발자는:

```txt
예쁜 화면
+
빠른 성능
```

둘 다 잡아야 합니다.

---

# 실무에서 가장 중요한 것

보통:

```txt
모바일에서도 잘 돌아가는가
```

가 매우 중요.

---

# 이번 단계 핵심 정리

```txt
Performance = 성능 최적화
FPS = 초당 프레임
draw call = GPU 렌더 요청
Instancing = 대량 렌더 최적화
LOD = 거리별 모델 변경
Frustum Culling = 화면 밖 제거
Texture 최적화 중요
Shader 최적화 중요
Shadow/Postprocessing 비용 큼
실무 핵심은 GPU 작업 줄이기
```
