# 수학(Math)이 왜 3D의 핵심인가

이 단계에서는:

```txt
왜 모든 3D/GPU/Shader 기술이
결국 수학 위에 존재하는가
```

를 배웁니다.

---

# 왜 수학이 중요한가

3D는 결국:

```txt
공간 계산
```

입니다.

---

# 즉 핵심

```txt
위치
회전
거리
방향
빛
```

모두 수학입니다.

---

# 이번 단계에서 배우는 것

```txt
Vector
Matrix
Dot Product
Cross Product
Quaternion
Trig
Interpolation
Linear Algebra
```

---

# 가장 중요한 현실

수학을 잘한다고:

```txt
무조건 좋은 그래픽 개발자
```

는 아닙니다.

---

# 하지만 중요한 것

```txt
수학 이해 수준이
그래픽 이해 깊이 결정
```

합니다.

---

# Vector란 무엇인가

3D에서 가장 중요한 개념.

---

# 의미

```txt
방향 + 크기
```

입니다.

---

# 예시

```txt
위치
속도
방향
힘
```

모두 vector 사용.

---

# vec3 예시

```txt
x y z
```

.

---

# 위치 벡터 예시

genui{"math_block_widget_always_prefetch_v2":{"content":"\\vec{p}=(x,y,z)"}}

---

# 왜 vector 중요한가

3D 대부분 계산은:

```txt
vector 연산
```

입니다.

---

# Vector Length란 무엇인가

```txt
벡터 길이
```

입니다.

---

# 거리 계산 핵심.

---

# 길이 공식

genui{"math_block_widget_always_prefetch_v2":{"content":"\\|\\vec{v}\\|=\\sqrt{x^2+y^2+z^2}"}}

---

# Normalize란 무엇인가

```txt
길이 1로 만드는 것
```

입니다.

---

# 왜 중요한가

```txt
방향만 필요할 때
```

사용.

---

# Normalize 결과

```txt
unit vector
```

라고 부름.

---

# Dot Product란 무엇인가

매우 중요한 계산.

---

# 의미

```txt
두 벡터 방향 유사도 계산
```

입니다.

---

# 공식

genui{"math_block_widget_always_prefetch_v2":{"content":"\\vec{a}\\cdot\\vec{b}=a_xb_x+a_yb_y+a_zb_z"}}

---

# 왜 중요한가

```txt
빛 계산
시야 계산
각도 계산
```

등에 사용.

---

# Dot 결과 특징

## 1

```txt
1에 가까움
```

→ 같은 방향.

---

# 2

```txt
0
```

→ 수직.

---

# 3

```txt
-1
```

→ 반대 방향.

---

# Lambert Lighting 핵심

빛 계산 기본 공식.

genui{"math_block_widget_always_prefetch_v2":{"content":"I=max(\\vec{N}\\cdot\\vec{L},0)"}}

---

# 의미

```txt
빛 방향과 표면 방향 유사도 계산
```

.

---

# Cross Product란 무엇인가

```txt
수직 방향 벡터 계산
```

입니다.

---

# 공식 의미

genui{"math_block_widget_always_prefetch_v2":{"content":"\\vec{a}\\times\\vec{b}"}}

---

# 어디에 사용하는가

```txt
normal 계산
회전 방향
좌표계 생성
```

.

---

# Matrix란 무엇인가

3D에서 매우 중요.

---

# 역할

```txt
변환(transform)
```

입니다.

---

# 대표 transform

```txt
이동
회전
크기
```

.

---

# 왜 matrix 사용하는가

```txt
여러 계산 한번에 가능
```

.

---

# Transform 핵심

보통:

genui{"math_block_widget_always_prefetch_v2":{"content":"M=T\\cdot R\\cdot S"}}

---

# 의미

```txt
Translation
Rotation
Scale
```

조합.

---

# Model Matrix란 무엇인가

```txt
객체 transform
```

입니다.

---

# View Matrix란 무엇인가

```txt
카메라 기준 변환
```

입니다.

---

# Projection Matrix란 무엇인가

```txt
3D → 2D 변환
```

입니다.

---

# 왜 필요한가

모니터는 결국:

```txt
2D 화면
```

이기 때문.

---

# Perspective Projection이란 무엇인가

```txt
원근감 계산
```

입니다.

---

# 가까우면 크게 보이는 이유

Perspective 계산 때문.

---

# Trigonometry(삼각함수)란 무엇인가

3D에서 매우 많이 사용.

---

# 대표 함수

```txt
sin
cos
tan
```

.

---

# 왜 중요한가

```txt
원형 운동
wave
rotation
```

계산 가능.

---

# 원 운동 공식

genui{"math_block_widget_always_prefetch_v2":{"content":"x=r\\cos(\\theta),\\ y=r\\sin(\\theta)"}}

---

# 어디에 사용하는가

```txt
카메라 orbit
wave shader
particle motion
```

.

---

# Quaternion이란 무엇인가

회전 계산 핵심 중 하나.

---

# 왜 사용하는가

Euler rotation 문제 해결 가능.

---

# Euler Rotation 문제란 무엇인가

```txt
Gimbal Lock
```

발생 가능.

---

# Gimbal Lock이란 무엇인가

회전 축 꼬임 문제.

---

# Quaternion 장점

```txt
부드러운 회전 가능
```

.

---

# Lerp란 무엇인가

```txt
선형 보간
```

입니다.

---

# 공식

genui{"math_block_widget_always_prefetch_v2":{"content":"Lerp(a,b,t)=a+(b-a)t"}}

---

# 왜 중요한가

```txt
부드러운 이동
```

가능.

---

# 어디에 사용하는가

```txt
camera movement
animation
smooth UI
```

.

---

# Slerp란 무엇인가

```txt
회전 보간
```

입니다.

---

# 왜 quaternion에서 사용하는가

```txt
자연스러운 회전 interpolation
```

가능.

---

# Noise도 결국 수학

```txt
패턴 함수
```

입니다.

---

# Shader도 결국 수학

왜냐하면:

```txt
픽셀마다 수학 계산
```

하기 때문.

---

# GPU란 무엇인가

사실상:

```txt
초고속 수학 계산기
```

에 가까움.

---

# Physics도 결국 수학

```txt
힘
속도
가속도
```

계산.

---

# 대표 공식

genui{"math_block_widget_always_prefetch_v2":{"content":"F=ma"}}

---

# Raytracing도 수학

```txt
광선과 geometry 교차 계산
```

입니다.

---

# AI와도 연결

AI 핵심은:

```txt
행렬(matrix) 연산
```

입니다.

---

# 왜 GPU가 AI에 강한가

행렬 계산 병렬 처리 가능.

---

# Vector Space란 무엇인가

AI에서도 매우 중요.

---

# 의미

```txt
데이터를 공간으로 표현
```

입니다.

---

# 왜 3D와 연결되는가

```txt
공간 사고 방식 공유
```

하기 때문.

---

# 당신에게 특히 중요한 이유

현재 관심사:

```txt
AI
데이터
GPU
```

모두:

```txt
수학 기반
```

입니다.

---

# 하지만 중요한 현실

수학을 전부 외울 필요는 없습니다.

---

# 더 중요한 것

```txt
왜 필요한지 이해
```

입니다.

---

# 실무 핵심 감각

```txt
수학은 문제 해결 도구
```

입니다.

---

# 좋은 그래픽 개발자 특징

```txt
수학 공포 없음
```

.

---

# 그리고 중요한 것

```txt
직접 실험하면서 익힘
```

.

---

# 추천 학습 흐름

```txt
Vector
→ Matrix
→ Shader Math
→ Procedural
→ GPU
```

.

---

# 실제 중요한 것

```txt
수학 자체보다
시각적 연결 감각
```

입니다.

---

# 예시

```txt
sin = wave
dot = lighting
matrix = transform
```

처럼 연결.

---

# 결국 중요한 것

3D는 단순 코딩이 아니라:

```txt
공간 수학 기반 인터페이스
```

입니다.

---

# 그리고 마지막 핵심

수학은 외우는 것이 아니라:

```txt
직접 움직여보며 이해
```

하는 것입니다.

---

# 이번 단계 핵심 정리

```txt
3D 핵심은 vector/matrix
Dot Product는 lighting 핵심
Cross Product는 수직 방향 계산
Matrix는 transform 핵심
Trig는 wave/rotation 핵심
Quaternion은 회전 핵심
Lerp는 부드러운 이동 핵심
GPU는 초고속 수학 계산기와 가까움
