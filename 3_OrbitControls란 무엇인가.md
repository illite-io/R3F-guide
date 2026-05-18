# OrbitControls란 무엇인가

`OrbitControls`는:

```txt
마우스로 카메라를 움직이게 해주는 기능
```

입니다.

쉽게 말하면:

```txt
3D 공간을 직접 돌려보는 기능
```

입니다.

---

# 이번 단계에서 배우는 것

```txt
OrbitControls
카메라 이동
줌 인/줌 아웃
회전
팬 이동
카메라 position
```

---

# 왜 OrbitControls가 중요한가

지금까지는:

```txt
고정된 카메라
```

였습니다.

하지만 실제 3D 서비스에서는:

```txt
사용자가 직접 공간 탐색
```

이 매우 중요합니다.

예시:

```txt
3D 쇼핑몰
3D 지도
3D 게임
건축 뷰어
제품 미리보기
```

---

# drei란 무엇인가

R3F에는 자주 사용하는 기능 모음 라이브러리가 있습니다.

이름은:

```txt
@react-three/drei
```

입니다.

쉽게 말하면:

```txt
R3F 유틸리티 모음집
```

입니다.

---

# 설치하기

```bash
npm install @react-three/drei
```

---

# OrbitControls 내부 원리

원래 Three.js에서는:

```js
new OrbitControls(camera, renderer.domElement)
```

처럼 직접 연결해야 합니다.

하지만 R3F에서는:

```jsx
<OrbitControls />
```

만 작성하면 됩니다.

---

# 최종 파일 구조

```txt
src/
  App.jsx
  components/
    CameraBox.jsx
```

---

# CameraBox 컴포넌트 만들기

## 파일 생성

```txt
src/components/CameraBox.jsx
```

---

# CameraBox 코드 작성

## `src/components/CameraBox.jsx`

```jsx
export default function CameraBox() {
  return (
    /*
      position={[0, 0, 0]}

      박스를 월드 중앙에 배치
    */
    <mesh position={[0, 0, 0]}>
      {/*
        박스 geometry
      */}
      <boxGeometry args={[1, 1, 1]} />

      {/*
        재질
      */}
      <meshStandardMaterial color="skyblue" />
    </mesh>
  );
}
```

---

# 카메라란 무엇인가

카메라는:

```txt
3D 세계를 바라보는 눈
```

입니다.

게임에서도 결국:

```txt
카메라가 보는 화면
```

이 출력됩니다.

---

# App 컴포넌트 수정

## `src/App.jsx`

```jsx
import { Canvas } from "@react-three/fiber";

/*
  OrbitControls 가져오기
*/
import { OrbitControls } from "@react-three/drei";

import CameraBox from "./components/CameraBox";

export default function App() {
  return (
    <div style={{ width: "100vw", height: "100vh" }}>
      {/*
        camera 속성으로
        기본 카메라 위치 설정

        position:
        [x, y, z]

        현재:
        x=3
        y=3
        z=5
      */}
      <Canvas
        camera={{
          position: [3, 3, 5],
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
          position={[3, 3, 3]}
          intensity={1}
        />

        {/*
          박스 출력
        */}
        <CameraBox />

        {/*
          OrbitControls 활성화
        */}
        <OrbitControls />
      </Canvas>
    </div>
  );
}
```

---

# position 이해하기

## 카메라 position

```jsx
position={[3, 3, 5]}
```

의 의미:

```txt
오른쪽 3
위쪽 3
뒤쪽 5
```

위치에서 원점을 바라본다는 뜻입니다.

---

# z축이 중요한 이유

Three.js 기본 카메라는:

```txt
z축 방향에서 원점을 바라봄
```

입니다.

즉:

```txt
카메라가 너무 가까우면 물체가 안 보임
```

상황이 발생합니다.

그래서 보통:

```txt
z 값을 뒤로 뺌
```

니다.

---

# fov란 무엇인가

fov는:

```txt
시야각(Field of View)
```

입니다.

---

# fov가 작은 경우

```txt
줌인 느낌
```

입니다.

예시:

```jsx
fov: 20
```

---

# fov가 큰 경우

```txt
광각 느낌
```

입니다.

예시:

```jsx
fov: 100
```

---

# OrbitControls 기능

## 마우스 왼쪽 드래그

```txt
회전
```

---

## 마우스 휠

```txt
확대 / 축소
```

---

## 마우스 오른쪽 드래그

```txt
카메라 이동(pan)
```

---

# OrbitControls 내부 동작

OrbitControls는 내부적으로:

```txt
카메라 position 변경
카메라 rotation 변경
```

을 계속 수행합니다.

즉:

```txt
카메라를 계속 움직여주는 시스템
```

입니다.

---

# 실무에서 매우 중요한 이유

3D 개발에서 가장 중요한 것 중 하나는:

```txt
카메라 제어
```

입니다.

왜냐하면:

```txt
사용자가 공간을 어떻게 보느냐
```

가 UX 핵심이기 때문입니다.

---

# 실무에서 자주 사용하는 설정

## 회전 비활성화

```jsx
<OrbitControls enableRotate={false} />
```

---

# 줌 비활성화

```jsx
<OrbitControls enableZoom={false} />
```

---

# 팬 이동 비활성화

```jsx
<OrbitControls enablePan={false} />
```

---

# 자동 회전

```jsx
<OrbitControls autoRotate />
```

---

# 자동 회전 속도

```jsx
<OrbitControls
  autoRotate
  autoRotateSpeed={3}
/>
```

---

# 실행 결과

```txt
마우스로 3D 박스를 자유롭게 회전 가능
휠로 확대/축소 가능
오른쪽 드래그로 이동 가능
```

---

# 이번 단계 핵심 정리

```txt
OrbitControls = 카메라 조작 시스템
camera = 3D 세계를 보는 눈
position = 카메라 위치
fov = 시야각
zoom = 확대/축소
pan = 화면 이동
rotate = 회전
```
