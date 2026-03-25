# 06. 카메라 (Cameras)

> PerspectiveCamera와 OrthographicCamera의 차이를 이해하고 올바르게 설정합니다.

## 카메라 종류

### 1. PerspectiveCamera (원근 카메라) - 가장 일반적

현실과 같이 **멀리 있을수록 작아 보이는** 원근감을 표현합니다.

```javascript
const camera = new THREE.PerspectiveCamera(
  75,   // fov: 수직 시야각 (도)
  2,    // aspect: 가로/세로 비율 (캔버스 width/height)
  0.1,  // near: 근평면 거리
  100   // far: 원평면 거리
);
camera.position.set(0, 0, 5);
```

#### fov (Field of View)

```
fov가 클수록 → 더 넓은 화각, 어안렌즈 효과
fov가 작을수록 → 망원렌즈 효과, 원근감 감소

일반적인 값:
- 45°: 자연스러운 사진 느낌
- 60°: 게임에서 흔한 값
- 75°: Three.js 기본값
- 90°+: VR, 광각 효과
```

#### aspect (종횡비)

```javascript
// 캔버스 크기가 변할 때마다 업데이트 필요
camera.aspect = canvas.clientWidth / canvas.clientHeight;
camera.updateProjectionMatrix(); // 변경 후 반드시 호출!
```

#### near / far (클리핑 평면)

```
near과 far의 비율이 너무 크면 Z-파이팅 발생!

// ❌ 나쁜 예
near = 0.00001, far = 100000  // 비율 = 10^10

// ✅ 좋은 예
near = 0.1, far = 1000  // 비율 = 10000
near = 1,   far = 10000 // 비율 = 10000
```

---

### 2. OrthographicCamera (정사영 카메라)

거리에 상관없이 **동일한 크기**로 렌더링됩니다. 원근감 없음.

```javascript
const camera = new THREE.OrthographicCamera(
  -10,  // left
  10,   // right
  10,   // top
  -10,  // bottom
  0.1,  // near
  100   // far
);
camera.zoom = 1;
camera.updateProjectionMatrix();
```

**캔버스 비율 맞추기:**

```javascript
function updateOrthoCamera(camera, canvas) {
  const aspect = canvas.clientWidth / canvas.clientHeight;
  const height = 10; // 뷰 높이
  camera.left   = -height * aspect;
  camera.right  =  height * aspect;
  camera.top    =  height;
  camera.bottom = -height;
  camera.updateProjectionMatrix();
}
```

**용도:**
- 2D 게임, 타일맵
- 기술 도면, CAD
- 아이소메트릭(등각) 뷰
- UI 요소

---

## 프러스텀 (Frustum)

카메라의 가시 영역을 나타내는 잘린 피라미드 형태:

```
                   far plane
       ┌───────────────────────────┐
      /│                           │
     / │                           │
    /  │                           │
   /   └───────────────────────────┘
  / near plane
 /
Camera
```

- **프러스텀 안:** 렌더링됨
- **프러스텀 밖:** 컬링(culling)되어 렌더링 안 됨

---

## Z-파이팅 (Z-Fighting)

near/far 비율이 너무 크면 GPU의 깊이 버퍼 정밀도가 부족해져 시각적 아티팩트 발생:

```javascript
// 증상: 두 면이 앞뒤로 깜빡거림
// 원인: GPU가 어느 면이 더 앞에 있는지 결정 불가

// 해결 1: near/far 값 최적화
camera.near = 1;     // 가능한 크게
camera.far  = 1000;  // 가능한 작게
camera.updateProjectionMatrix();

// 해결 2: logarithmicDepthBuffer (GPU에 따라 더 느릴 수 있음)
const renderer = new THREE.WebGLRenderer({ logarithmicDepthBuffer: true });
```

---

## 카메라 헬퍼

다른 카메라의 프러스텀을 씬에서 시각화:

```javascript
const mainCamera = new THREE.PerspectiveCamera(75, 2, 0.1, 50);
const helperCamera = new THREE.PerspectiveCamera(75, 2, 0.1, 50);

// helperCamera로 씬을 보면서 mainCamera의 프러스텀 확인
const cameraHelper = new THREE.CameraHelper(mainCamera);
scene.add(cameraHelper);

// 렌더링은 helperCamera로
renderer.render(scene, helperCamera);
```

---

## 카메라 제어

### OrbitControls (마우스로 카메라 회전)

```javascript
import { OrbitControls } from 'three/addons/controls/OrbitControls.js';

const controls = new OrbitControls(camera, renderer.domElement);
controls.target.set(0, 0, 0); // 중심점
controls.update();

// 애니메이션 루프에서
function animate() {
  controls.update();
  renderer.render(scene, camera);
  requestAnimationFrame(animate);
}
```

### 카메라 직접 제어

```javascript
// 위치
camera.position.set(x, y, z);

// 방향
camera.lookAt(target); // 특정 점을 향함
camera.lookAt(0, 0, 0); // 원점을 향함

// 카메라가 씬 그래프에 있을 때 로컬 좌표계 이동
camera.translateZ(-speed); // 앞으로 이동
camera.rotateY(angle);     // 좌우 회전
```

---

## 비교 요약

| 특성 | PerspectiveCamera | OrthographicCamera |
|------|------------------|-------------------|
| 원근감 | O | X |
| 깊이감 | 자연스러움 | 없음 |
| 주 용도 | 3D 씬, 게임 | 2D, CAD, UI |
| 설정 파라미터 | fov, aspect, near, far | left, right, top, bottom, near, far |
| 크기 기준 | 각도 (fov) | 단위 거리 |

---

## 예제 파일

- **[index.html](./index.html)** - Perspective vs Orthographic 실시간 전환 + OrbitControls

## 다음 단계

- [07-shadows](../07-shadows/README.md) - 실시간 그림자 설정
