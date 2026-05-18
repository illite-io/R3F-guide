# Shader 수학이란 무엇인가

이 단계에서는:

```txt
R3F와 Shader에서 반드시 만나게 되는 핵심 수학
```

을 배웁니다.

---

# 왜 Shader 수학이 중요한가

Shader는 결국:

```txt
GPU 수학 프로그램
```

입니다.

---

# 즉 중요한 것

```txt
수학 이해
=
표현력 증가
```

입니다.

---

# 이번 단계에서 배우는 것

```txt
Vector
Dot Product
Cross Product
Normalize
Lerp
Sin
Cos
Noise
Distance
Step
Smoothstep
```

---

# 가장 중요한 현실

Shader는:

```txt
수학을 그림으로 만드는 기술
```

입니다.

---

# Vector란 무엇인가

Vector는:

```txt
방향 + 크기
```

입니다.

---

# vec2란 무엇인가

```txt
x,y
```

입니다.

---

# vec3란 무엇인가

```txt
x,y,z
```

입니다.

---

# vec4란 무엇인가

```txt
x,y,z,w
```

또는:

```txt
r,g,b,a
```

입니다.

---

# 왜 Vector가 중요한가

3D는 결국:

```txt
위치와 방향 계산
```

이기 때문.

---

# Shader에서 자주 보는 코드

```glsl
vec3 color =
  vec3(1.0,0.0,0.0);
```

---

# 의미

```txt
빨간색
```

입니다.

---

# Normalize란 무엇인가

```txt
길이를 1로 만드는 것
```

입니다.

---

# 왜 중요한가

방향 계산 표준화 가능.

---

# normalize 예시

```glsl
vec3 dir =
  normalize(position);
```

---

# Dot Product란 무엇인가

매우 중요한 개념.

---

# Dot Product 의미

```txt
두 벡터 방향 유사도 계산
```

입니다.

---

# 값 범위

```txt
-1 ~ 1
```

입니다.

---

# 결과 의미

```txt
1   = 같은 방향
0   = 직각
-1  = 반대 방향
```

.

---

# 왜 Shader에서 중요한가

Lighting 핵심 계산.

---

# 대표 예시

```glsl
float light =
  dot(normal, lightDir);
```

---

# normal이란 무엇인가

```txt
표면 방향 벡터
```

입니다.

---

# Cross Product란 무엇인가

```txt
수직 방향 벡터 계산
```

입니다.

---

# 왜 사용하는가

```txt
회전
법선 계산
카메라 방향
```

등.

---

# Length란 무엇인가

```txt
벡터 길이
```

입니다.

---

# 예시

```glsl
float d =
  length(position);
```

---

# Distance란 무엇인가

```txt
두 점 거리 계산
```

입니다.

---

# 왜 중요한가

원형 효과 많이 사용.

---

# 예시

```glsl
float d =
  distance(uv, center);
```

---

# UV 다시 이해

```txt
0~1 texture 좌표
```

입니다.

---

# 원형 마스크 예시

```glsl
float mask =
  step(0.5, distance(uv, center));
```

---

# Step이란 무엇인가

```txt
경계 기준 0/1 반환
```

입니다.

---

# 왜 중요한가

```txt
마스크 효과
```

구현 가능.

---

# Smoothstep이란 무엇인가

매우 중요한 함수.

---

# 의미

```txt
부드러운 경계 생성
```

입니다.

---

# 왜 많이 사용하는가

step은:

```txt
경계가 너무 딱딱
```

합니다.

---

# smoothstep 결과

```txt
부드러운 gradient
```

생성.

---

# Lerp란 무엇인가

매우 중요한 개념.

---

# Lerp 의미

```txt
두 값 사이 보간
```

입니다.

---

# GLSL에서는 보통

```glsl
mix(a,b,t)
```

사용.

---

# 예시

```glsl
vec3 color =
  mix(red, blue, 0.5);
```

---

# 결과

```txt
중간 색상
```

.

---

# 왜 중요한가

Animation 핵심.

---

# Sin이란 무엇인가

```txt
파동 함수
```

입니다.

---

# Shader에서 매우 중요

왜냐하면:

```txt
wave animation
```

가능하기 때문.

---

# 예시

```glsl
float wave =
  sin(time);
```

---

# Cos도 동일

```txt
파동 계산
```

.

---

# 가장 많이 사용하는 조합

```txt
sin + time
```

입니다.

---

# 왜 중요한가

```txt
반복 animation
```

쉽게 가능.

---

# Shader animation 핵심

보통:

```txt
time uniform
```

사용.

---

# 예시

```glsl
pos.y +=
  sin(pos.x + uTime);
```

---

# 결과

```txt
물결 효과
```

.

---

# Frequency란 무엇인가

```txt
반복 횟수
```

입니다.

---

# Amplitude란 무엇인가

```txt
파동 크기
```

입니다.

---

# 예시

```glsl
sin(x * 10.0)
```

---

# 의미

```txt
더 촘촘한 wave
```

.

---

# Noise란 무엇인가

매우 중요한 Shader 개념.

---

# 의미

```txt
랜덤 패턴 생성
```

입니다.

---

# 왜 중요한가

자연은:

```txt
완벽한 반복 없음
```

.

---

# 그래서 필요한 것

```txt
Noise
```

.

---

# Noise 활용 예시

```txt
불
물
연기
구름
지형
```

---

# Perlin Noise란 무엇인가

대표적인 noise 알고리즘.

---

# FBM이란 무엇인가

```txt
Fractal Brownian Motion
```

입니다.

---

# 왜 사용하는가

복잡한 자연 패턴 생성 가능.

---

# Clamp란 무엇인가

```txt
값 범위 제한
```

입니다.

---

# 예시

```glsl
value =
  clamp(value,0.0,1.0);
```

---

# 왜 중요한가

Shader 값 폭주 방지.

---

# Remap이란 무엇인가

```txt
값 범위 변환
```

입니다.

---

# 예시

```txt
-1~1
→
0~1
```

변환.

---

# 가장 자주 하는 remap

```glsl
value =
  value * 0.5 + 0.5;
```

---

# 왜 중요한가

sin 결과는:

```txt
-1~1
```

이기 때문.

---

# Polar Coordinates란 무엇인가

```txt
원형 좌표 계산
```

입니다.

---

# 왜 중요한가

```txt
원형 effect
소용돌이
레이더
```

등 구현 가능.

---

# atan 함수란 무엇인가

```txt
각도 계산
```

입니다.

---

# 왜 중요

회전 effect 구현 가능.

---

# Rotation Matrix란 무엇인가

```txt
회전 계산 행렬
```

입니다.

---

# Shader에서 중요한 이유

```txt
UV 회전
패턴 회전
wave 회전
```

가능.

---

# Fresnel이란 무엇인가

매우 유명한 Shader 효과.

---

# 의미

```txt
가장자리 빛 강조
```

입니다.

---

# 왜 많이 사용하는가

```txt
홀로그램
에너지
실드
```

등.

---

# Fresnel 핵심 계산

보통:

```glsl
dot(viewDir, normal)
```

기반.

---

# 왜 중요한가

현대 Sci-Fi 느낌 핵심.

---

# Alpha란 무엇인가

```txt
투명도
```

입니다.

---

# Shader에서 중요한 이유

```txt
Particle
유리
에너지
```

효과.

---

# Gradient란 무엇인가

```txt
색상 부드러운 변화
```

입니다.

---

# 왜 중요한가

현대 UI/Shader 핵심.

---

# RGB와 HSV 차이

RGB:

```txt
색 직접 표현
```

.

---

# HSV

```txt
색상 기반 제어
```

.

---

# Shader 실무 핵심 감각

좋은 Shader는 보통:

```txt
단순 수학 조합
```

입니다.

---

# 초보자 실수

복잡한 공식만 찾음.

---

# 실제 중요한 것

```txt
sin
dot
mix
noise
```

조합.

---

# Shader 실력 성장 방법

```txt
작은 effect 많이 만들기
```

입니다.

---

# 추천 연습

```txt
gradient
wave
circle
glow
noise
```

.

---

# ShaderToy란 무엇인가

매우 유명한 Shader 학습 사이트.

---

# 왜 좋은가

```txt
실시간 Shader 실험 가능
```

.

---

# Shader 실무 핵심

결국:

```txt
수학으로 시각 효과 만드는 능력
```

입니다.

---

# 당신에게 특히 중요한 이유

데이터 시각화와 Shader 조합은:

```txt
매우 강력한 표현 가능
```

하기 때문.

---

# 예시

```txt
에너지 흐름
거래량 pulse
AI network glow
```

.

---

# 결국 중요한 것

Shader 수학은:

```txt
그래픽 언어
```

입니다.

---

# 이번 단계 핵심 정리

```txt
Shader는 GPU 수학 프로그램
Vector 계산 매우 중요
dot = 방향 유사도
mix = 보간
sin/cos = wave animation
noise = 자연 패턴 생성
smoothstep = 부드러운 경계
distance = 원형 계산
Shader 핵심은 수학 조합
