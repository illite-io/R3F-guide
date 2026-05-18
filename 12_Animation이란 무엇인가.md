# Animation이란 무엇인가

Animation은:

```txt
3D 객체를 시간에 따라 변화시키는 것
```

입니다.

쉽게 말하면:

```txt
움직임 만들기
```

입니다.

---

# 왜 Animation이 중요한가

실제 3D 서비스 대부분은:

```txt
움직임 존재
```

합니다.

예시:

```txt
게임 캐릭터
카메라 이동
UI 효과
모델 회전
문 열림
차량 이동
```

즉:

```txt
Animation은 3D 핵심
```

입니다.

---

# 이번 단계에서 배우는 것

```txt
useFrame
delta
clock
elapsedTime
lerp
sin/cos animation
rotation animation
position animation
scale animation
easing
```

---

# Animation의 핵심 구조

Three.js/R3F 애니메이션은 대부분:

```txt
매 프레임 값 변경
```

입니다.

즉:

```txt
position 변경
rotation 변경
scale 변경
```

을 계속 수행합니다.

---

# useFrame 다시 이해

```jsx
useFrame(() => {})
```

는:

```txt
매 프레임 실행
```

입니다.

보통:

```txt
초당 약 60번 실행
```

됩니다.

---

# 가장 중요한 개념

Animation은 결국:

```txt
숫자를 계속 변경
```

하는 것입니다.

예시:

```jsx
rotation.y += 0.01
```

---

# 회전 애니메이션 기본 예제

## `src/components/RotatingSphere.jsx`

```jsx
import { useRef }
  from "react";

import { useFrame }
  from "@react-three/fiber";

export default function RotatingSphere() {
  /*
    실제 mesh 저장
  */
  const meshRef = useRef();

  /*
    매 프레임 실행
  */
  useFrame(() => {
    /*
      y축 회전 증가
    */
    meshRef.current.rotation.y += 0.01;
  });

  return (
    <mesh ref={meshRef}>
      <sphereGeometry
        args={[1, 32, 32]}
      />

      <meshStandardMaterial
        color="hotpink"
      />
    </mesh>
  );
}
```

---

# 왜 회전하는가

```jsx
rotation.y += 0.01
```

는:

```txt
매 프레임마다 회전값 증가
```

입니다.

즉:

```txt
0
0.01
0.02
0.03
...
```

처럼 계속 증가합니다.

---

# delta란 무엇인가

매우 중요한 개념입니다.

---

# 문제 상황

현재 방식:

```jsx
rotation.y += 0.01
```

은:

```txt
컴퓨터 성능에 따라 속도 차이 발생
```

가능합니다.

---

# 왜 그런가

빠른 컴퓨터:

```txt
초당 프레임 많음
→ 더 빨리 회전
```

느린 컴퓨터:

```txt
초당 프레임 적음
→ 더 느리게 회전
```

---

# delta 해결 방법

```jsx
useFrame((state, delta) => {})
```

의:

```txt
delta
```

는:

```txt
이전 프레임과 현재 프레임 사이 시간
```

입니다.

---

# delta 기반 회전

```jsx
useFrame((state, delta) => {
  meshRef.current.rotation.y += delta;
});
```

---

# 왜 delta가 중요한가

이 방식은:

```txt
FPS 독립적 animation
```

입니다.

즉:

```txt
모든 컴퓨터에서 비슷한 속도
```

보장.

---

# 실무에서는 거의 delta 사용

왜냐하면:

```txt
기기 성능 다양
```

하기 때문입니다.

---

# elapsedTime이란 무엇인가

```jsx
state.clock.elapsedTime
```

은:

```txt
앱 시작 후 흐른 시간
```

입니다.

---

# elapsedTime 예시

```txt
0
0.1
0.2
1.0
2.0
```

계속 증가합니다.

---

# sin animation이란 무엇인가

매우 자주 사용하는 패턴입니다.

---

# sin 기본 원리

genui{"math_block_widget_always_prefetch_v2":{"content":"y=\\sin(x)"}}

결과:

```txt
반복 파형
```

입니다.

---

# 위아래 움직임 예시

```jsx
useFrame((state) => {
  const time =
    state.clock.elapsedTime;

  meshRef.current.position.y =
    Math.sin(time);
});
```

---

# 결과

```txt
위아래 반복 이동
```

입니다.

---

# 왜 많이 사용하는가

게임에서:

```txt
떠다니는 효과
마법 효과
호버 효과
```

등에 매우 자주 사용.

---

# cos animation

genui{"math_block_widget_always_prefetch_v2":{"content":"y=\\cos(x)"}}

도 자주 사용합니다.

---

# 원형 움직임 만들기

```jsx
useFrame((state) => {
  const time =
    state.clock.elapsedTime;

  meshRef.current.position.x =
    Math.cos(time) * 3;

  meshRef.current.position.z =
    Math.sin(time) * 3;
});
```

---

# 결과

```txt
원을 그리며 이동
```

합니다.

---

# 왜 원이 되는가

```txt
cos = x축
sin = z축
```

조합 때문입니다.

---

# scale animation

```jsx
useFrame((state) => {
  const time =
    state.clock.elapsedTime;

  const size =
    Math.sin(time) * 0.5 + 1.5;

  meshRef.current.scale.set(
    size,
    size,
    size
  );
});
```

---

# 결과

```txt
커졌다 작아졌다 반복
```

합니다.

---

# lerp란 무엇인가

매우 중요한 실무 개념입니다.

---

# lerp 의미

```txt
부드러운 보간(interpolation)
```

입니다.

---

# lerp 사용 예시

```jsx
mesh.position.x = THREE.MathUtils.lerp(
  mesh.position.x,
  targetX,
  0.1
);
```

---

# 의미

```txt
현재 위치에서
목표 위치로
천천히 이동
```

입니다.

---

# 왜 lerp가 중요한가

lerp를 사용하면:

```txt
부드러운 움직임
```

생성 가능.

---

# easing이란 무엇인가

```txt
속도 변화 animation
```

입니다.

예시:

```txt
천천히 시작
빠르게 이동
천천히 멈춤
```

---

# 왜 easing이 중요한가

현실적인 움직임은 보통:

```txt
갑자기 시작/정지 안 함
```

입니다.

---

# 실무에서 easing 사용 예시

```txt
카메라 이동
UI animation
캐릭터 이동
```

---

# useFrame 내부 동작

브라우저는:

```txt
requestAnimationFrame
```

기반으로 동작합니다.

즉:

```txt
브라우저 렌더링 루프
```

와 연결됩니다.

---

# R3F animation 핵심

실무에서는 대부분:

```txt
useFrame + ref
```

조합입니다.

---

# 왜 state animation을 안 쓰는가

React state animation은:

```txt
리렌더링 발생
```

합니다.

즉:

```txt
3D에는 비효율적
```

입니다.

---

# 실무에서 자주 사용하는 animation 종류

```txt
Idle Animation
Hover Animation
Camera Animation
Character Animation
Particle Animation
UI Motion
```

---

# Character Animation

GLB 모델에는:

```txt
걷기
달리기
점프
```

animation 포함 가능.

---

# useAnimations란 무엇인가

drei에서 제공하는 animation Hook입니다.

---

# 기본 사용 예시

```jsx
const { actions }
  = useAnimations(animations, group);

actions.Run.play();
```

---

# AnimationMixer란 무엇인가

Three.js 내부 animation 시스템입니다.

---

# R3F 내부 구조

R3F animation은 결국:

```txt
Three.js AnimationMixer
```

기반입니다.

---

# 실무에서 중요한 개념

좋은 animation은:

```txt
3D 퀄리티 체감 핵심
```

입니다.

실제로:

```txt
같은 모델이라도
animation 품질에 따라
완전히 달라 보임
```

니다.

---

# 게임 엔진도 동일

Unity
Unreal
Three.js

모두 핵심은:

```txt
transform animation
```

입니다.

---

# transform이란 무엇인가

```txt
position
rotation
scale
```

전체를 의미합니다.

---

# 이번 단계 핵심 정리

```txt
Animation = 시간 기반 변화
useFrame = 매 프레임 실행
delta = 프레임 간 시간
elapsedTime = 시작 후 경과 시간
sin/cos = 반복 움직임
lerp = 부드러운 이동
easing = 속도 변화
transform = position/rotation/scale
실무 핵심은 useFrame + ref
```
