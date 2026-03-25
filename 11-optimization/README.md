# 11. 최적화 (Optimization)

> Three.js 씬의 성능을 향상시키는 핵심 최적화 기법을 학습합니다.

## 성능 측정

최적화 전 반드시 성능을 측정하세요:

```javascript
import Stats from 'three/addons/libs/stats.module.js';

const stats = new Stats();
document.body.appendChild(stats.dom);

function animate() {
  stats.begin();
  renderer.render(scene, camera);
  stats.end();
  requestAnimationFrame(animate);
}
```

**브라우저 DevTools:**
- Chrome: Performance 탭 → Record
- `renderer.info` 확인:
```javascript
console.log(renderer.info.render);
// { calls: 드로우콜 수, triangles: 삼각형 수, ... }
```

---

## 1. 인스턴싱 (Instancing)

동일한 지오메트리를 수천 개 그릴 때 **드로우콜**을 1개로 줄입니다.

### 기존 방식 (느림)
```javascript
// N개의 메시 = N번의 드로우콜
for (let i = 0; i < 10000; i++) {
  const mesh = new THREE.Mesh(geometry, material);
  mesh.position.set(x, y, z);
  scene.add(mesh);
}
```

### InstancedMesh (빠름)
```javascript
const count = 10000;
const mesh = new THREE.InstancedMesh(geometry, material, count);

const matrix = new THREE.Matrix4();
const position = new THREE.Vector3();
const rotation = new THREE.Euler();
const quaternion = new THREE.Quaternion();
const scale = new THREE.Vector3(1, 1, 1);

for (let i = 0; i < count; i++) {
  position.set(
    (Math.random() - 0.5) * 100,
    (Math.random() - 0.5) * 100,
    (Math.random() - 0.5) * 100
  );
  rotation.set(Math.random() * Math.PI, Math.random() * Math.PI, 0);
  quaternion.setFromEuler(rotation);

  matrix.compose(position, quaternion, scale);
  mesh.setMatrixAt(i, matrix);
}

mesh.instanceMatrix.needsUpdate = true;
scene.add(mesh);
```

### 인스턴스 색상 설정

```javascript
const mesh = new THREE.InstancedMesh(geometry, material, count);
const color = new THREE.Color();

for (let i = 0; i < count; i++) {
  color.setHSL(i / count, 1, 0.5);
  mesh.setColorAt(i, color);
}
mesh.instanceColor.needsUpdate = true;
```

---

## 2. 지오메트리 병합 (Merge Geometry)

서로 다른 위치의 정적 오브젝트를 하나의 지오메트리로 병합:

```javascript
import { mergeGeometries } from 'three/addons/utils/BufferGeometryUtils.js';

const geometries = [];
for (let i = 0; i < 1000; i++) {
  const geo = new THREE.BoxGeometry(1, 1, 1);

  // 각 지오메트리를 원하는 위치로 이동
  const matrix = new THREE.Matrix4();
  matrix.setPosition(
    Math.random() * 100 - 50,
    Math.random() * 100 - 50,
    Math.random() * 100 - 50
  );
  geo.applyMatrix4(matrix);
  geometries.push(geo);
}

// 하나로 병합 → 드로우콜 1개
const mergedGeo = mergeGeometries(geometries);
const mesh = new THREE.Mesh(mergedGeo, material);
scene.add(mesh);
```

**주의:** 병합된 후에는 개별 조작 불가능. 정적 오브젝트에 적합.

---

## 3. LOD (Level of Detail)

카메라 거리에 따라 다른 해상도의 지오메트리를 사용:

```javascript
import { LOD } from 'three';

const lod = new LOD();

// 가까울 때: 고폴리곤
const highGeo = new THREE.SphereGeometry(1, 32, 32);
lod.addLevel(new THREE.Mesh(highGeo, mat), 0);    // 0~10 거리

// 중간 거리: 중폴리곤
const midGeo = new THREE.SphereGeometry(1, 16, 8);
lod.addLevel(new THREE.Mesh(midGeo, mat), 10);   // 10~50 거리

// 멀 때: 저폴리곤
const lowGeo = new THREE.SphereGeometry(1, 4, 2);
lod.addLevel(new THREE.Mesh(lowGeo, mat), 50);   // 50+ 거리

scene.add(lod);

// 매 프레임 업데이트 필요
lod.update(camera);
```

---

## 4. Frustum Culling (자동)

카메라 뷰 밖의 오브젝트는 자동으로 렌더링 제외됩니다:

```javascript
// 기본적으로 자동 활성화
mesh.frustumCulled = true;  // 기본값

// 항상 렌더링 (특수한 경우)
mesh.frustumCulled = false;
```

**주의:** 커스텀 쉐이더로 오브젝트를 변형할 때는 `frustumCulled = false` 필요.

---

## 5. 렌더링 온 디맨드 (Render on Demand)

움직임이 없을 때는 렌더링 생략:

```javascript
let needsRender = true;

// 변경사항 발생 시에만 렌더 요청
controls.addEventListener('change', () => { needsRender = true; });

function animate() {
  requestAnimationFrame(animate);

  if (needsRender) {
    renderer.render(scene, camera);
    needsRender = false;
  }
}
```

---

## 6. 텍스처 최적화

```javascript
// 1. 적절한 해상도 사용 (2의 거듭제곱)
// 512×512, 1024×1024, 2048×2048

// 2. 압축 텍스처 사용 (KTX2/Basis)
import { KTX2Loader } from 'three/addons/loaders/KTX2Loader.js';

// 3. 밉맵 비활성화 (필요 없을 때)
texture.generateMipmaps = false;
texture.minFilter = THREE.LinearFilter;

// 4. 텍스처 해제
function dispose(texture) {
  texture.dispose();
}
```

---

## 7. 메모리 관리

```javascript
// 지오메트리 해제
geometry.dispose();

// 머티리얼 해제
material.dispose();

// 텍스처 해제
texture.dispose();

// 렌더 타겟 해제
renderTarget.dispose();

// 씬에서 제거 후 해제
scene.remove(mesh);
mesh.geometry.dispose();
mesh.material.dispose();
```

---

## 최적화 체크리스트

- [ ] `renderer.info`로 드로우콜/삼각형 수 확인
- [ ] 동일 지오메트리는 `InstancedMesh` 사용
- [ ] 정적 오브젝트는 지오메트리 병합
- [ ] 텍스처 해상도 최소화 (필요한 크기만)
- [ ] 불필요한 조명 제거
- [ ] `MeshStandardMaterial` 대신 `MeshPhongMaterial` 고려 (저사양)
- [ ] 그림자 맵 크기 최소화
- [ ] 씬 변화 없으면 Render on Demand
- [ ] 사용 완료된 리소스 `dispose()` 호출

---

## 예제 파일

- **[index.html](./index.html)** - 일반 Mesh vs InstancedMesh 성능 비교

## 다음 단계

- [12-solutions](../12-solutions/README.md) - 실전 솔루션 (모델 로딩, 마우스 피킹 등)
