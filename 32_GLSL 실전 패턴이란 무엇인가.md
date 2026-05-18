# GLSL 실전 패턴이란 무엇인가

이 단계에서는:

```txt
실무 Shader에서 반복적으로 사용하는 핵심 GLSL 패턴
```

을 배웁니다.

---

# 왜 GLSL 패턴이 중요한가

실무 Shader는 보통:

```txt
복잡한 공식 암기
```

보다:

```txt
작은 패턴 조합
```

으로 만들어집니다.

---

# 이번 단계에서 배우는 것

```txt
UV 패턴
Glow 패턴
Grid 패턴
Pulse 패턴
Scanline
Fresnel
Distortion
Noise Animation
```

---

# 가장 중요한 현실

좋은 Shader는 보통:

```txt
작은 수학 조합
```

입니다.

---

# UV 기반 Gradient 패턴

가장 기본적인 Shader 패턴.

---

# 예시

```glsl
vec3 color =
  vec3(vUv.x);
```

---

# 결과

```txt
왼쪽 → 오른쪽 gradient
```

.

---

# 왜 중요한가

모든 Shader의 시작점.

---

# 세로 Gradient

```glsl
vec3 color =
  vec3(vUv.y);
```

---

# 결과

```txt
아래 → 위 gradient
```

.

---

# 2색 Gradient

```glsl
vec3 color =
  mix(red, blue, vUv.x);
```

---

# 왜 mix가 중요한가

```txt
보간(interpolation)
```

핵심이기 때문.

---

# Circle Mask 패턴

매우 많이 사용.

---

# 예시

```glsl
float d =
  distance(vUv, vec2(0.5));

float mask =
  step(0.3, d);
```

---

# 결과

```txt
원형 mask 생성
```

.

---

# Smooth Circle 패턴

실무에서 더 자주 사용.

---

# 예시

```glsl
float circle =
  smoothstep(
    0.3,
    0.29,
    distance(vUv, center)
  );
```

---

# 왜 smoothstep 사용하는가

```txt
부드러운 경계 생성
```

가능.

---

# Glow 패턴

Sci-Fi 느낌 핵심.

---

# 예시

```glsl
float glow =
  0.02 / distance(vUv, center);
```

---

# 결과

```txt
중앙 빛남
```

.

---

# 왜 glow가 중요한가

```txt
에너지
홀로그램
네온
```

표현 핵심.

---

# Pulse Animation 패턴

매우 자주 사용.

---

# 예시

```glsl
float pulse =
  sin(uTime * 3.0);
```

---

# 결과

```txt
깜빡이는 효과
```

.

---

# 왜 중요한가

```txt
생동감 증가
```

.

---

# Pulse 밝기 조절

```glsl
pulse =
  pulse * 0.5 + 0.5;
```

---

# 왜 필요한가

sin은:

```txt
-1~1
```

범위이기 때문.

---

# Scanline 패턴

사이버펑크 느낌 핵심.

---

# 예시

```glsl
float line =
  sin(vUv.y * 200.0);
```

---

# 결과

```txt
줄무늬 효과
```

.

---

# 움직이는 Scanline

```glsl
float line =
  sin(vUv.y * 200.0 + uTime);
```

---

# 결과

```txt
흐르는 줄 효과
```

.

---

# Grid 패턴

매우 많이 사용.

---

# 예시

```glsl
vec2 grid =
  fract(vUv * 10.0);
```

---

# fract란 무엇인가

```txt
소수 부분만 반환
```

입니다.

---

# 결과

```txt
반복 패턴 생성
```

.

---

# Grid Line 생성

```glsl
float line =
  step(0.95, grid.x);
```

---

# 왜 중요한가

```txt
HUD
UI
데이터 패널
```

등 구현 가능.

---

# Checker Pattern

체커보드 패턴.

---

# 예시

```glsl
float checker =
  step(
    0.5,
    mod(floor(vUv.x * 10.0)
    + floor(vUv.y * 10.0), 2.0)
  );
```

---

# 왜 중요한가

```txt
반복 패턴 이해
```

가능.

---

# Noise Distortion 패턴

매우 실무적.

---

# 예시

```glsl
uv += noise * 0.02;
```

---

# 결과

```txt
화면 왜곡
```

.

---

# 어디에 사용하는가

```txt
열기
물결
글리치
에너지
```

.

---

# UV Rotation 패턴

매우 중요.

---

# 예시 개념

```glsl
uv -= 0.5;
uv *= rotationMatrix;
uv += 0.5;
```

---

# 왜 사용하는가

```txt
패턴 회전
```

가능.

---

# Radial Gradient 패턴

원형 gradient.

---

# 예시

```glsl
float radial =
  distance(vUv, center);
```

---

# 결과

```txt
중앙 기준 gradient
```

.

---

# Fresnel 패턴

매우 유명한 Shader 패턴.

---

# 예시

```glsl
float fresnel =
  pow(
    1.0 - dot(viewDir, normal),
    3.0
  );
```

---

# 결과

```txt
가장자리 빛남
```

.

---

# 왜 중요한가

```txt
Sci-Fi 느낌 핵심
```

.

---

# Rim Light 패턴

Fresnel 기반 효과.

---

# 어디에 사용하는가

```txt
캐릭터
에너지
홀로그램
```

.

---

# Dissolve 패턴

매우 유명한 게임 Shader.

---

# 개념

```txt
Noise 기반 사라짐 효과
```

.

---

# 예시

```glsl
float dissolve =
  step(threshold, noise);
```

---

# 왜 많이 사용하는가

```txt
텔레포트
소멸
마법
```

등.

---

# Glitch 패턴

매우 많이 사용.

---

# 예시

```glsl
uv.x +=
  sin(uv.y * 50.0 + uTime)
  * 0.01;
```

---

# 결과

```txt
화면 깨짐 느낌
```

.

---

# Water Wave 패턴

대표적인 Shader 패턴.

---

# 예시

```glsl
pos.y +=
  sin(pos.x * 5.0 + uTime)
  * 0.1;
```

---

# 결과

```txt
물결 움직임
```

.

---

# Layered Wave 패턴

실무에서는 보통:

```txt
wave 여러 개 조합
```

사용.

---

# 예시

```glsl
wave += sin(x * 3.0);
wave += sin(x * 7.0);
```

---

# 왜 중요한가

더 자연스러운 결과 생성.

---

# FBM 패턴

매우 실무적인 noise 패턴.

---

# 개념

```txt
noise 여러 번 중첩
```

.

---

# 결과

```txt
복잡한 자연 패턴
```

.

---

# Color Palette 패턴

Shader 실무 핵심.

---

# 왜 중요한가

좋은 색 조합이:

```txt
퀄리티 차이 매우 큼
```

.

---

# 자주 사용하는 방식

```glsl
vec3 color =
  mix(colorA, colorB, value);
```

---

# Hologram 패턴

대표적인 Sci-Fi Shader.

---

# 보통 사용하는 조합

```txt
Fresnel
Scanline
Glow
Noise
```

.

---

# Fire Shader 패턴

보통:

```txt
Noise
Gradient
Distortion
```

조합.

---

# Energy Shader 패턴

매우 많이 사용.

---

# 보통 조합

```txt
Glow
Pulse
Fresnel
Noise
```

.

---

# HUD Shader 패턴

UI 느낌 Shader.

---

# 자주 사용하는 것

```txt
Grid
Line
Glow
Circle
```

.

---

# Data Visualization Shader 패턴

당신에게 특히 중요.

---

# 예시

```txt
데이터 pulse
heatmap
network glow
flow line
```

.

---

# 왜 강력한가

복잡한 데이터 표현 가능.

---

# 실무 Shader 핵심 감각

좋은 Shader는:

```txt
작은 패턴 조합
```

입니다.

---

# 초보자 실수

처음부터:

```txt
거대한 Shader 작성
```

.

---

# 추천 방식

```txt
작은 effect 조합
```

.

---

# Shader 실력 빨리 느는 방법

```txt
패턴 100개 직접 구현
```

입니다.

---

# 추천 연습

```txt
Glow
Grid
Scanline
Wave
Noise
Fresnel
```

.

---

# ShaderToy 추천 이유

```txt
Shader 실험 매우 빠름
```

.

---

# 실무에서 중요한 것

```txt
효과 자체보다
언제 사용하는가
```

.

---

# 즉 중요한 것

```txt
목적 기반 Shader
```

.

---

# 결국 Shader란 무엇인가

```txt
수학으로 시각 효과 만드는 기술
```

입니다.

---

# 이번 단계 핵심 정리

```txt
실무 Shader는 작은 패턴 조합
Glow/Fresnel 매우 중요
Scanline/Grid는 Sci-Fi 핵심
Noise는 자연 효과 핵심
mix/smoothstep 매우 자주 사용
Pulse animation 많이 사용
Shader 핵심은 목적 기반 조합
