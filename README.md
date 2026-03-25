# Three.js 마스터리 학습 가이드

> Three.js 공식 매뉴얼(https://threejs.org/manual/)을 기반으로 기초부터 실전까지 단계별로 학습하는 프로젝트입니다.

## 학습 구조

```
threejs-mastery/
├── 01-basics/              # 기초 - 첫 씬 만들기, 반응형 디자인
├── 02-scene-graph/         # 씬 그래프 - 계층 구조와 변환
├── 03-materials/           # 머티리얼 - 표면 속성과 종류
├── 04-textures/            # 텍스처 - 이미지 매핑
├── 05-lights/              # 조명 - 빛의 종류와 특성
├── 06-cameras/             # 카메라 - 원근법과 정사영
├── 07-shadows/             # 그림자 - 그림자 맵과 설정
├── 08-fog/                 # 안개 - 거리 기반 안개 효과
├── 09-render-targets/      # 렌더 타겟 - 텍스처로 렌더링
├── 10-primitives/          # 기본 도형 - 내장 지오메트리
├── 11-optimization/        # 최적화 - 성능 향상 기법
└── 12-solutions/           # 실전 솔루션 - 로딩, 피킹, 포스트프로세싱
```

## 학습 순서

1. **[01-basics](./01-basics/README.md)** - Three.js 파이프라인 이해, 첫 큐브 렌더링
2. **[02-scene-graph](./02-scene-graph/README.md)** - 부모-자식 관계, 태양계 예제
3. **[03-materials](./03-materials/README.md)** - 머티리얼 종류 비교, PBR 재질
4. **[04-textures](./04-textures/README.md)** - 텍스처 로딩, 필터링, 래핑
5. **[05-lights](./05-lights/README.md)** - 6가지 조명 타입 완전 정복
6. **[06-cameras](./06-cameras/README.md)** - PerspectiveCamera vs OrthographicCamera
7. **[07-shadows](./07-shadows/README.md)** - 실시간 그림자 설정
8. **[08-fog](./08-fog/README.md)** - Fog / FogExp2 효과
9. **[09-render-targets](./09-render-targets/README.md)** - 오프스크린 렌더링
10. **[10-primitives](./10-primitives/README.md)** - BoxGeometry, SphereGeometry 등
11. **[11-optimization](./11-optimization/README.md)** - 드로우콜 최소화, 인스턴싱
12. **[12-solutions](./12-solutions/README.md)** - GLB 로딩, 마우스 피킹, 포스트프로세싱

## 빠른 시작

각 섹션의 `index.html` 파일을 로컬 서버로 실행합니다:

```bash
# Python 내장 서버 사용
python3 -m http.server 8080

# 또는 Node.js live-server 사용
npx live-server
```

브라우저에서 `http://localhost:8080/01-basics/` 접속

## Three.js 버전

이 프로젝트는 **Three.js r169+** 를 CDN import map으로 사용합니다.

```html
<script type="importmap">
{
  "imports": {
    "three": "https://cdn.jsdelivr.net/npm/three@0.169.0/build/three.module.js",
    "three/addons/": "https://cdn.jsdelivr.net/npm/three@0.169.0/examples/jsm/"
  }
}
</script>
```

## 참고 자료

- [Three.js 공식 매뉴얼](https://threejs.org/manual/)
- [Three.js 공식 문서](https://threejs.org/docs/)
- [Three.js GitHub](https://github.com/mrdoob/three.js)
- [Three.js 예제](https://threejs.org/examples/)
