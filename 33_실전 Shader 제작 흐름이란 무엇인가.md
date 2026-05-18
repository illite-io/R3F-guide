# 실전 Shader 제작 흐름이란 무엇인가

이 단계에서는:

```txt
실무에서 실제 Shader를 어떻게 설계하고 만드는가
```

를 배웁니다.

---

# 왜 제작 흐름이 중요한가

많은 초보자가:

```txt
Shader 공식만 외움
```

니다.

하지만 실무는:

```txt
목적 중심 설계
```

입니다.

---

# 이번 단계에서 배우는 것

```txt
Shader 설계 흐름
실무 제작 순서
디버깅 방식
레이어 조합
Shader 최적화
Shader 구조화
```

---

# 가장 중요한 현실

좋은 Shader는:

```txt
거대한 수학 공식
```

이 아닙니다.

---

# 실제로는

```txt
작은 effect 레이어 조합
```

입니다.

---

# 실무 Shader 제작 순서

보통:

```txt
1. 목적 정의
2. 형태 정의
3. 움직임 정의
4. 색상 정의
5. 디테일 추가
6. 최적화
```

흐름.

---

# 가장 먼저 해야 하는 것

```txt
무엇을 만들 것인가
```

입니다.

---

# 나쁜 접근

```txt
일단 Noise 넣기
```

.

---

# 좋은 접근

```txt
에너지 흐름 표현
```

같이:

```txt
목적 먼저 정의
```

.

---

# 예시

```txt
홀로그램 만들기
```

라고 가정.

---

# 첫 번째 질문

```txt
홀로그램의 핵심 느낌은 무엇인가?
```

.

---

# 보통 답

```txt
빛남
투명함
scanline
noise
glow
```

.

---

# 즉 중요한 것

Shader는:

```txt
시각 요소 분석
```

부터 시작.

---

# 두 번째 단계

```txt
기본 형태 만들기
```

.

---

# 보통 가장 먼저 만드는 것

```glsl
vec3 color =
  vec3(vUv.x);
```

같은:

```txt
기본 gradient
```

.

---

# 왜 중요한가

복잡한 Shader도 결국:

```txt
기초 패턴 위
```

에 쌓임.

---

# 세 번째 단계

```txt
움직임 추가
```

.

---

# 가장 많이 사용하는 것

```txt
time uniform
```

.

---

# 예시

```glsl
float pulse =
  sin(uTime);
```

---

# 결과

```txt
살아있는 느낌
```

추가.

---

# 네 번째 단계

```txt
Noise 추가
```

.

---

# 왜 중요한가

완벽한 패턴은:

```txt
너무 인공적
```

보임.

---

# Noise 역할

```txt
자연스러운 불규칙성
```

추가.

---

# 다섯 번째 단계

```txt
Glow/Fresnel 추가
```

.

---

# 왜 중요한가

Sci-Fi 느낌 핵심.

---

# 실무 Shader 핵심 감각

좋은 Shader는 보통:

```txt
단순 레이어 조합
```

입니다.

---

# 예시 구조

```txt
Base Color
+
Gradient
+
Noise
+
Glow
+
Animation
```

.

---

# Shader 레이어란 무엇인가

```txt
효과를 층처럼 쌓는 것
```

입니다.

---

# 왜 중요한가

복잡한 효과를:

```txt
관리 가능
```

하게 만듦.

---

# 실무에서 매우 중요한 것

```txt
효과 분리
```

.

---

# 나쁜 Shader 특징

```txt
모든 계산 한 곳
```

.

---

# 좋은 Shader 특징

```txt
기능별 분리
```

.

---

# 추천 구조

```glsl
float getGlow() {}
float getNoise() {}
float getMask() {}
```

같은 함수 분리.

---

# 왜 중요한가

```txt
디버깅 쉬움
```

.

---

# Shader 디버깅 핵심 방법

매우 중요.

---

# 가장 많이 사용하는 방법

```glsl
gl_FragColor =
  vec4(vec3(value),1.0);
```

.

---

# 왜 사용하는가

숫자를:

```txt
흑백으로 시각화 가능
```

.

---

# 예시

```glsl
float noise = getNoise();

gl_FragColor =
  vec4(vec3(noise),1.0);
```

---

# 결과

```txt
noise 상태 확인 가능
```

.

---

# 실무에서 가장 중요한 Shader 디버깅 감각

```txt
중간 값 시각화
```

입니다.

---

# UV 디버깅 예시

```glsl
gl_FragColor =
  vec4(vUv,0.0,1.0);
```

---

# 결과

```txt
UV 방향 확인 가능
```

.

---

# 왜 중요한가

Shader 문제 대부분:

```txt
좌표 문제
```

이기 때문.

---

# Shader 실무 제작 흐름 핵심

```txt
작게 만들고 확인 반복
```

입니다.

---

# 초보자 실수

한 번에:

```txt
거대한 Shader 작성
```

.

---

# 왜 위험한가

문제 발생 시:

```txt
원인 추적 어려움
```

.

---

# 추천 방식

```txt
1줄 추가
→ 확인
→ 반복
```

.

---

# 실무 Shader 최적화

매우 중요.

---

# 왜 중요한가

Shader는:

```txt
GPU 전체 픽셀 계산
```

하기 때문.

---

# 위험한 패턴

```txt
복잡한 loop
많은 noise
과도한 branch
```

.

---

# Branch란 무엇인가

```txt
if문 분기
```

입니다.

---

# 왜 GPU에서 위험한가

병렬 처리 효율 감소 가능.

---

# 그래서 실무 추천

가능하면:

```txt
수학 기반 계산
```

선호.

---

# Texture vs Procedural

매우 중요한 선택.

---

# Procedural이란 무엇인가

```txt
수학 기반 생성
```

입니다.

---

# 장점

```txt
동적 생성 가능
```

.

---

# 단점

```txt
GPU 계산 비용 증가 가능
```

.

---

# Texture 장점

```txt
빠른 샘플링
```

.

---

# 단점

```txt
메모리 사용 증가
```

.

---

# 실무에서는 보통 혼합 사용

```txt
Texture + Procedural
```

조합.

---

# Shader와 Postprocessing 관계

많은 후처리도 결국:

```txt
Shader
```

입니다.

---

# 예시

```txt
Bloom
Glitch
Blur
DOF
```

.

---

# Fullscreen Shader란 무엇인가

```txt
전체 화면 처리 Shader
```

입니다.

---

# 어디에 사용하는가

```txt
후처리 효과
```

.

---

# ShaderMaterial vs RawShaderMaterial

## ShaderMaterial

Three.js helper 포함.

---

# RawShaderMaterial

완전 순수 GLSL.

---

# 실무에서는 ShaderMaterial 많이 사용

왜냐하면:

```txt
편리함
```

.

---

# ShaderToy 스타일 Shader

보통:

```txt
fullscreen fragment shader
```

구조.

---

# 왜 좋은 학습 방식인가

Shader 집중 학습 가능.

---

# 하지만 실무는 다름

실무에서는:

```txt
3D object와 결합
```

되는 경우 많음.

---

# Vertex Shader 중요한 이유

초보자는 fragment shader만 집중.

---

# 하지만 실제 실무는

```txt
vertex deformation
```

매우 중요.

---

# 예시

```txt
물결
깃발
지형
에너지 표면
```

.

---

# Vertex Animation 핵심

보통:

```txt
position 조작
```

입니다.

---

# Shader와 Data Visualization

당신에게 특히 중요.

---

# 예시

```txt
거래량 pulse
heatmap glow
AI network effect
```

.

---

# 왜 Shader가 강력한가

```txt
정보 강조 가능
```

하기 때문.

---

# 좋은 Shader 특징

```txt
정보 전달 강화
```

입니다.

---

# 단순 화려함만 추구 위험

실무에서는:

```txt
의미 없는 effect
```

싫어하는 경우 많음.

---

# 즉 중요한 것

```txt
목적 기반 연출
```

.

---

# Shader 색상 중요성

좋은 색 조합은:

```txt
퀄리티 체감 크게 증가
```

.

---

# 추천 색 조합

```txt
cyan
purple
blue
orange
```

Sci-Fi 계열 많이 사용.

---

# 하지만 가장 중요한 것

```txt
프로젝트 목적에 맞는 색
```

입니다.

---

# Shader 학습 추천 방식

```txt
작은 effect
→ 조합
→ 반복
```

.

---

# 추천 실습

```txt
Glow
Hologram
Energy
Grid
Heatmap
Water
```

.

---

# Shader 실력 진짜 성장 방법

```txt
직접 디자인 분석
```

입니다.

---

# 예시

```txt
게임 UI
영화 효과
사이버펑크 장면
```

보고:

```txt
어떤 패턴 조합인지 분석
```

.

---

# 결국 중요한 것

Shader는:

```txt
시각 언어
```

입니다.

---

# 그리고 실무 핵심

```txt
효과 자체보다
언제 왜 사용하는가
```

입니다.

---

# 이번 단계 핵심 정리

```txt
실무 Shader는 레이어 조합
목적 중심 설계 중요
Noise/Glow/Fresnel 자주 사용
중간 값 시각화 디버깅 중요
작게 만들고 반복 확인 중요
Shader는 정보 전달 도구 가능
효과보다 목적이 중요
