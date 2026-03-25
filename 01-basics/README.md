# 01. 기초 (Basics)

> Three.js의 핵심 렌더링 파이프라인을 이해하고 첫 3D 씬을 만듭니다.

## 핵심 개념

### Three.js란?

Three.js는 WebGL의 저수준 복잡성(점, 선, 삼각형)을 추상화하는 3D 라이브러리입니다. 씬, 조명, 그림자, 머티리얼, 텍스처, 3D 수학 등을 처리합니다.

### 렌더링 파이프라인

```
Scene (씬)
  └── Mesh (메시)
        ├── Geometry (지오메트리) - 형태 정의
        └── Material (머티리얼) - 표면 속성

Camera (카메라) - 어디서 볼지
Renderer (렌더러) - 화면에 그리기
```

---

## 핵심 컴포넌트 설명

### 1. Renderer (렌더러)

```javascript
const renderer = new THREE.WebGLRenderer({ antialias: true, canvas });
```

- 씬을 캔버스에 그리는 주 객체
- `antialias: true` → 계단 현상(aliasing) 제거
- 캔버스를 직접 전달하면 재사용성 증가

### 2. PerspectiveCamera (원근 카메라)

```javascript
const camera = new THREE.PerspectiveCamera(fov, aspect, near, far);
//                                          75    2     0.1   100
camera.position.z = 5;
```

| 파라미터 | 설명 |
|---------|------|
| `fov` | 수직 시야각 (Field of View), 단위: 도(°) |
| `aspect` | 캔버스 가로/세로 비율 |
| `near` | 근평면 - 이보다 가까운 것은 안 보임 |
| `far` | 원평면 - 이보다 먼 것은 안 보임 |

카메라는 기본적으로 **-Z 방향**을 바라보고, **+Y가 위**입니다.

**프러스텀(Frustum)**: 카메라의 가시 영역. 잘린 피라미드 형태.

```
       ____
      /    \
     / near \
    /________\
   /          \
  /    far     \
 /______________\
```

### 3. Scene (씬)

```javascript
const scene = new THREE.Scene();
```

- 씬 그래프의 루트(최상위)
- 모든 3D 오브젝트가 이곳에 추가됨

### 4. Geometry (지오메트리)

```javascript
const geometry = new THREE.BoxGeometry(1, 1, 1); // 너비, 높이, 깊이
```

- 3D 도형의 버텍스(꼭짓점) 데이터 정의
- 동일한 지오메트리를 여러 메시에서 **재사용 가능** → 메모리 절약

### 5. Material (머티리얼)

```javascript
const material = new THREE.MeshPhongMaterial({ color: 0x44aa88 });
```

- 표면의 시각적 속성 정의 (색상, 광택, 텍스처 등)
- `MeshBasicMaterial` → 조명 영향 없음 (가장 빠름)
- `MeshPhongMaterial` → 조명 영향 있음, 픽셀 단위 계산

### 6. Mesh (메시)

```javascript
const cube = new THREE.Mesh(geometry, material);
scene.add(cube);
```

- 지오메트리 + 머티리얼 + 위치/회전/크기를 합친 오브젝트
- `scene.add()`로 씬에 추가해야 렌더링됨

### 7. Light (조명)

```javascript
const light = new THREE.DirectionalLight(0xFFFFFF, 3);
light.position.set(-1, 2, 4);
scene.add(light);
```

- `MeshPhongMaterial` 등 조명을 받는 머티리얼에 필수
- `MeshBasicMaterial`은 조명 없이도 색상 표시

---

## 렌더링 루프 (Animation Loop)

```javascript
function animate(time) {
  time *= 0.001; // 밀리초 → 초 변환

  cube.rotation.x = time;
  cube.rotation.y = time;

  renderer.render(scene, camera);
  requestAnimationFrame(animate);
}
requestAnimationFrame(animate);
```

- `requestAnimationFrame` → 브라우저 리프레시율에 맞춰 자동 호출 (보통 60fps)
- `time` 파라미터 → 페이지 로드 후 경과 시간(ms)

---

## 반응형 디자인

캔버스 크기가 변할 때 렌더러와 카메라를 업데이트해야 합니다:

```javascript
function resizeRendererToDisplaySize(renderer) {
  const canvas = renderer.domElement;
  const width = canvas.clientWidth;
  const height = canvas.clientHeight;
  const needResize = canvas.width !== width || canvas.height !== height;

  if (needResize) {
    renderer.setSize(width, height, false); // false: CSS 크기 변경 안 함
  }
  return needResize;
}

function animate() {
  if (resizeRendererToDisplaySize(renderer)) {
    const canvas = renderer.domElement;
    camera.aspect = canvas.clientWidth / canvas.clientHeight;
    camera.updateProjectionMatrix(); // 반드시 호출!
  }

  renderer.render(scene, camera);
  requestAnimationFrame(animate);
}
```

### HD-DPI (레티나 디스플레이) 처리

```javascript
// 권장 방법: devicePixelRatio 직접 계산
const pixelRatio = window.devicePixelRatio;
const width = Math.floor(canvas.clientWidth * pixelRatio);
const height = Math.floor(canvas.clientHeight * pixelRatio);

// 비권장 방법 (숨겨진 동작 발생)
// renderer.setPixelRatio(window.devicePixelRatio);
```

---

## ES6 모듈 설정

```html
<script type="importmap">
{
  "imports": {
    "three": "https://cdn.jsdelivr.net/npm/three@0.169.0/build/three.module.js",
    "three/addons/": "https://cdn.jsdelivr.net/npm/three@0.169.0/examples/jsm/"
  }
}
</script>

<script type="module">
import * as THREE from 'three';
import { OrbitControls } from 'three/addons/controls/OrbitControls.js';
</script>
```

---

## 예제 파일

- **[index.html](./index.html)** - 회전하는 큐브 + 반응형 처리 완성본

## 다음 단계

- [02-scene-graph](../02-scene-graph/README.md) - 씬 그래프와 부모-자식 관계 학습
