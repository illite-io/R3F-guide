# Shader 아트와 Procedural Generation이란 무엇인가

이 단계에서는:

```txt
코드만으로 세계를 생성하는
Procedural Generation과 Shader Art
```

를 배웁니다.

---

# 왜 Procedural이 중요한가

미래 실시간 그래픽 핵심 중 하나이기 때문.

---

# Procedural이란 무엇인가

```txt
알고리즘 기반 자동 생성
```

입니다.

---

# 기존 방식 차이

기존:

```txt
사람이 직접 제작
```

.

---

# Procedural

```txt
코드가 자동 생성
```

.

---

# 이번 단계에서 배우는 것

```txt
Procedural Generation
Shader Art
Noise
FBM
Domain Warping
Signed Distance Field
Raymarching
Generative Design
```

---

# 가장 중요한 이해

Procedural 핵심은:

```txt
수학으로 세계 생성
```

입니다.

---

# 왜 강력한가

```txt
무한 생성 가능
```

.

---

# 대표 활용 분야

```txt
게임
영화
AI
시뮬레이션
```

.

---

# 대표 예시

```txt
Minecraft
No Man's Sky
```

.

---

# 왜 Procedural 사용했는가

```txt
거대한 세계 직접 제작 불가능
```

하기 때문.

---

# Noise 다시 이해

Procedural 핵심 기초.

---

# Noise 역할

```txt
자연스러운 불규칙성 생성
```

입니다.

---

# 왜 중요한가

현실은:

```txt
완벽한 반복 없음
```

.

---

# 대표 Noise 종류

```txt
Perlin
Simplex
Voronoi
Value Noise
```

.

---

# Perlin Noise 특징

```txt
부드러운 패턴
```

.

---

# 어디에 많이 사용하는가

```txt
구름
지형
불
물
```

.

---

# Voronoi Noise란 무엇인가

```txt
세포 형태 패턴
```

입니다.

---

# 왜 유명한가

```txt
자연 구조 표현 가능
```

.

---

# 예시

```txt
돌
균열
세포
```

.

---

# FBM이란 무엇인가

```txt
Fractal Brownian Motion
```

입니다.

---

# 의미

```txt
noise 여러 번 중첩
```

.

---

# 왜 중요한가

복잡한 자연 패턴 생성 가능.

---

# 예시

```txt
산
구름
연기
```

.

---

# Octave란 무엇인가

```txt
noise layer 반복 수
```

입니다.

---

# 왜 많아질수록 자연스러운가

```txt
세부 디테일 증가
```

.

---

# Domain Warping이란 무엇인가

매우 유명한 고급 기법.

---

# 의미

```txt
좌표 자체를 noise로 왜곡
```

입니다.

---

# 왜 강력한가

매우 유기적 패턴 생성 가능.

---

# 예시

```txt
용암
에너지
외계 지형
```

.

---

# Signed Distance Field(SDF)란 무엇인가

매우 중요한 Shader 개념.

---

# 의미

```txt
표면까지 거리 함수
```

입니다.

---

# 왜 혁신적인가

```txt
수학으로 형태 생성 가능
```

.

---

# Circle SDF 예시

genui{"math_block_widget_always_prefetch_v2":{"content":"d=\\|p\\|-r"}}

---

# 의미

```txt
점과 원 경계 거리 계산
```

.

---

# 왜 중요한가

```txt
고급 procedural shape 가능
```

.

---

# SDF 장점

```txt
부드러운 결합 가능
```

.

---

# Smooth Union이란 무엇인가

```txt
형태 자연스럽게 합치기
```

입니다.

---

# 왜 강력한가

```txt
유기적인 모델링 가능
```

.

---

# Raymarching이란 무엇인가

매우 유명한 Shader 기술.

---

# 의미

```txt
광선을 조금씩 전진시키며 탐색
```

입니다.

---

# 왜 사용하는가

```txt
SDF 기반 3D 표현 가능
```

.

---

# Raytracing과 차이

Raymarching은 보통:

```txt
거리 함수 기반
```

.

---

# Raymarching 핵심 아이디어

```txt
거리만큼 앞으로 이동
```

입니다.

---

# 왜 효율적인가

불필요한 공간 건너뛰기 가능.

---

# Raymarching 대표 분야

```txt
Shader Art
Fractal
Sci-Fi Visual
```

.

---

# Fractal이란 무엇인가

```txt
반복 자기 유사 구조
```

입니다.

---

# 왜 Procedural과 잘 맞는가

수학 기반 반복 구조 때문.

---

# 대표 Fractal

```txt
Mandelbrot
Julia
Menger Sponge
```

.

---

# Shader Art란 무엇인가

```txt
Shader 기반 예술 표현
```

입니다.

---

# 왜 독특한가

```txt
수학 자체가 예술 표현
```

가능.

---

# ShaderToy가 유명한 이유

```txt
실시간 Shader Art 공유 가능
```

.

---

# Generative Art란 무엇인가

```txt
알고리즘 기반 예술 생성
```

입니다.

---

# AI와도 연결 가능

```txt
AI + Procedural Art
```

가능성 존재.

---

# 왜 강력한가

```txt
무한 패턴 생성 가능
```

.

---

# Procedural Terrain이란 무엇인가

```txt
자동 지형 생성
```

입니다.

---

# 보통 사용하는 것

```txt
Noise Heightmap
```

.

---

# Heightmap이란 무엇인가

```txt
높이 정보 데이터
```

입니다.

---

# 왜 지형 생성 가능한가

값 높이를:

```txt
지형 높이로 사용 가능
```

.

---

# Cave Generation이란 무엇인가

```txt
동굴 자동 생성
```

입니다.

---

# Cellular Automata란 무엇인가

```txt
셀 기반 시뮬레이션
```

입니다.

---

# 예시

```txt
생명 시뮬레이션
동굴 생성
```

.

---

# L-System이란 무엇인가

```txt
식물 성장 알고리즘
```

입니다.

---

# 왜 유명한가

```txt
나무 생성 가능
```

.

---

# Particle Procedural과 연결 가능

```txt
GPU particle world
```

생성 가능.

---

# AI와 Procedural 연결 가능성

매우 흥미로운 분야.

---

# 예시

```txt
AI 기반 procedural world
```

.

---

# 왜 가능성 있는가

AI는:

```txt
패턴 생성 강함
```

.

---

# Procedural과 게임 산업

매우 중요한 분야.

---

# 이유

```txt
제작 비용 감소 가능
```

.

---

# 하지만 중요한 현실

완전 자동 생성만으로는:

```txt
재미 보장 어려움
```

.

---

# 그래서 중요한 것

```txt
디자인 감각
```

입니다.

---

# 좋은 Procedural 특징

```txt
의도된 randomness
```

존재.

---

# 나쁜 Procedural 특징

```txt
무작위처럼만 보임
```

.

---

# 실무 핵심 감각

```txt
통제 가능한 randomness
```

입니다.

---

# Procedural Shader 실무 활용

```txt
물
불
에너지
구름
홀로그램
```

.

---

# 왜 Shader와 잘 맞는가

```txt
GPU 병렬 처리 가능
```

.

---

# GPU 시대 중요 가능성

앞으로는:

```txt
실시간 생성형 그래픽
```

증가 가능성 있음.

---

# 당신 관심사와 연결 가능

예시:

```txt
AI 데이터 procedural visualization
```

.

---

# 또는

```txt
에너지 흐름 procedural effect
```

.

---

# 왜 강력한가

```txt
데이터 + 시각 표현 결합 가능
```

.

---

# 미래 가능성 있는 조합

```txt
AI
+
Procedural
+
GPU
+
Realtime Simulation
```

.

---

# 결국 중요한 것

Procedural은 단순 랜덤이 아니라:

```txt
수학 기반 생성 시스템
```

입니다.

---

# 그리고 Shader Art 핵심

```txt
수학을 시각 경험으로 바꾸는 것
```

입니다.

---

# 이번 단계 핵심 정리

```txt
Procedural = 알고리즘 기반 생성
Noise/FBM 매우 중요
SDF는 거리 기반 형태 생성
Raymarching은 SDF 렌더링 핵심
Procedural은 게임/AI와 잘 연결됨
좋은 procedural은 통제 가능한 randomness
Shader Art는 수학 기반 예술 표현
미래는 AI + Procedural + GPU 가능성 존재
