# Postprocessing이란 무엇인가

이 단계에서는:

```txt
R3F/Three.js에서 영화 같은 화면을 만드는 핵심 기술인
Postprocessing(후처리)
```

를 배웁니다.

---

# 왜 Postprocessing이 중요한가

좋은 3D 화면 퀄리티는 대부분:

```txt
후처리 효과
```

영향이 큽니다.

---

# 예시

```txt
Bloom
DOF
Glitch
Film Grain
Motion Blur
SSAO
```

등.

---

# 이번 단계에서 배우는 것

```txt
EffectComposer
RenderPass
Bloom
Depth Of Field
SSAO
Tone Mapping
Color Grading
FXAA
```

---

# 가장 중요한 이해

Postprocessing은:

```txt
렌더링 이후 화면 추가 처리
```

입니다.

---

# 기본 렌더링 흐름

보통:

```txt
Scene Render
→ Texture 저장
→ Fullscreen Shader 처리
→ 화면 출력
```

흐름.

---

# 왜 강력한가

```txt
전체 화면을 한 번 더 조작 가능
```

하기 때문.

---

# Framebuffer 다시 이해

```txt
렌더 결과 저장 공간
```

입니다.

---

# Render Target이란 무엇인가

```txt
렌더 결과를 texture로 저장
```

입니다.

---

# 왜 필요한가

후처리는:

```txt
화면 결과 texture 필요
```

하기 때문.

---

# EffectComposer란 무엇인가

Three.js 후처리 핵심 시스템.

---

# 역할

```txt
후처리 파이프라인 관리
```

입니다.

---

# RenderPass란 무엇인가

```txt
기본 scene 렌더링 단계
```

입니다.

---

# 왜 필요한가

후처리도 결국:

```txt
원본 화면 필요
```

.

---

# 기본 구조

```jsx
<EffectComposer>
  <Bloom />
</EffectComposer>
```

.

---

# 대표 라이브러리

```txt
@react-three/postprocessing
```

.

---

# 설치

```bash
npm install @react-three/postprocessing
```

---

# Bloom이란 무엇인가

매우 유명한 효과.

---

# 의미

```txt
밝은 영역 빛 번짐
```

입니다.

---

# 왜 많이 사용하는가

```txt
에너지
네온
Sci-Fi
```

느낌 강화 가능.

---

# Bloom 핵심 원리

보통:

```txt
밝은 영역 추출
→ blur
→ 원본 합성
```

.

---

# 왜 Glow 느낌 나는가

빛이:

```txt
퍼져 보이기 때문
```

.

---

# 하지만 중요한 현실

Bloom 과하면:

```txt
화면 뿌옇게 됨
```

.

---

# 좋은 Bloom 특징

```txt
강조만 살짝
```

입니다.

---

# Threshold란 무엇인가

```txt
Bloom 적용 밝기 기준
```

입니다.

---

# Intensity란 무엇인가

```txt
Bloom 강도
```

입니다.

---

# Radius란 무엇인가

```txt
Bloom 퍼짐 범위
```

입니다.

---

# Depth Of Field(DOF)란 무엇인가

```txt
초점 심도 효과
```

입니다.

---

# 현실 카메라 특징

```txt
초점 영역만 선명
```

.

---

# DOF 역할

```txt
시선 집중 유도
```

입니다.

---

# 하지만 주의점

DOF는:

```txt
GPU 비용 큼
```

.

---

# Motion Blur란 무엇인가

```txt
움직임 잔상 효과
```

입니다.

---

# 왜 사용하는가

```txt
속도감 증가
```

가능.

---

# 하지만 위험한 것

과한 motion blur는:

```txt
가독성 감소
```

가능.

---

# SSAO란 무엇인가

```txt
Screen Space Ambient Occlusion
```

입니다.

---

# 의미

```txt
접촉 그림자 강화
```

.

---

# 왜 중요한가

```txt
입체감 증가
```

.

---

# 예시

```txt
벽 모서리
바닥 접촉 부분
```

더 어두워짐.

---

# 왜 화면이 현실감 있어지는가

현실에서는:

```txt
빛이 완벽히 퍼지지 않음
```

.

---

# Tone Mapping이란 무엇인가

매우 중요한 후처리 개념.

---

# 의미

```txt
HDR → 모니터 색상 변환
```

입니다.

---

# HDR이란 무엇인가

```txt
높은 밝기 범위
```

입니다.

---

# 왜 Tone Mapping 필요한가

모니터는:

```txt
표현 가능한 밝기 제한
```

존재.

---

# 대표 Tone Mapping

```txt
ACES
Reinhard
Linear
```

.

---

# ACES가 많이 사용되는 이유

```txt
영화 같은 색감
```

가능.

---

# Color Grading이란 무엇인가

```txt
전체 화면 색감 조정
```

입니다.

---

# 왜 중요한가

분위기 결정 가능.

---

# 예시

```txt
차가운 blue tone
따뜻한 orange tone
```

.

---

# LUT란 무엇인가

```txt
색상 변환 테이블
```

입니다.

---

# Film Grain이란 무엇인가

```txt
필름 노이즈 효과
```

입니다.

---

# 왜 사용하는가

```txt
디지털 느낌 감소
```

가능.

---

# Vignette란 무엇인가

```txt
화면 가장자리 어둡게
```

입니다.

---

# 왜 사용하는가

```txt
중앙 집중 유도
```

.

---

# Glitch Effect란 무엇인가

```txt
화면 깨짐 효과
```

입니다.

---

# 왜 많이 사용하는가

```txt
사이버펑크
AI 오류
데이터 표현
```

등.

---

# Chromatic Aberration이란 무엇인가

```txt
색상 분리 효과
```

입니다.

---

# 현실 카메라 특징 기반

렌즈 색 분리 현상 표현.

---

# 왜 Sci-Fi 느낌 나는가

```txt
디지털 왜곡 느낌
```

주기 때문.

---

# FXAA란 무엇인가

```txt
Fast Approximate Anti Aliasing
```

입니다.

---

# Anti Aliasing이란 무엇인가

```txt
계단 현상 제거
```

입니다.

---

# 왜 중요한가

3D edge가:

```txt
톱니처럼 보일 수 있음
```

.

---

# FXAA 장점

```txt
빠름
```

.

---

# 단점

```txt
약간 흐려질 수 있음
```

.

---

# MSAA란 무엇인가

```txt
고급 안티앨리어싱
```

입니다.

---

# 하지만 비용 큼

GPU 성능 더 필요.

---

# Postprocessing 실무 핵심

좋은 후처리는:

```txt
존재감이 과하지 않음
```

입니다.

---

# 초보자 실수

```txt
효과 전부 다 넣기
```

.

---

# 결과

```txt
너무 무겁고 난잡한 화면
```

.

---

# 실무 추천

```txt
핵심 효과만 사용
```

.

---

# 가장 자주 사용하는 조합

```txt
Bloom
Tone Mapping
Color Correction
```

.

---

# Sci-Fi 조합 예시

```txt
Bloom
Glitch
Chromatic Aberration
```

.

---

# 자연 풍경 조합 예시

```txt
DOF
SSAO
Tone Mapping
```

.

---

# Postprocessing 왜 비싼가

대부분:

```txt
Fullscreen Fragment Shader
```

기반이기 때문.

---

# 즉 중요한 것

```txt
해상도 높을수록 비용 증가
```

.

---

# 모바일에서 특히 주의

```txt
Blur 계열 효과 위험
```

.

---

# 성능 최적화 팁

```txt
효과 개수 줄이기
해상도 낮추기
조건부 활성화
```

.

---

# Unreal/Unity도 동일

현대 엔진 대부분:

```txt
후처리 매우 중요
```

.

---

# 왜 영화 같은 느낌 나는가

실제 카메라도:

```txt
렌즈 기반 후처리 존재
```

하기 때문.

---

# Postprocessing과 Shader 관계

후처리도 결국:

```txt
Shader
```

입니다.

---

# Fullscreen Quad란 무엇인가

```txt
화면 전체 rectangle
```

입니다.

---

# 왜 사용하는가

전체 화면 shader 적용 가능.

---

# 당신에게 특히 중요한 활용

```txt
데이터 강조
AI visualization
에너지 흐름 강조
```

등.

---

# 예시

```txt
거래량 glow
위험 영역 pulse
```

.

---

# 결국 중요한 것

후처리는 단순 효과가 아니라:

```txt
정보 전달 강화 도구
```

입니다.

---

# 그리고 실무 핵심

```txt
효과보다 목적
```

입니다.

---

# 이번 단계 핵심 정리

```txt
Postprocessing = 렌더 이후 화면 처리
Bloom은 가장 많이 사용되는 효과
DOF는 시선 집중 유도 가능
SSAO는 입체감 강화
Tone Mapping 매우 중요
후처리 대부분 fullscreen shader 기반
효과 과하면 UX 나빠질 수 있음
좋은 후처리는 목적 중심 사용
