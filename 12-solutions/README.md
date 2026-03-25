# 12. 실전 솔루션 (Solutions)

> 실제 프로젝트에서 자주 사용하는 Three.js 패턴과 솔루션을 학습합니다.

## 목차

1. [GLTF 모델 로딩](#1-gltf-모델-로딩)
2. [마우스 피킹 (Raycasting)](#2-마우스-피킹-raycasting)
3. [OrbitControls](#3-orbitcontrols)
4. [배경 / 스카이박스](#4-배경--스카이박스)
5. [포스트프로세싱](#5-포스트프로세싱)
6. [커스텀 지오메트리 (BufferGeometry)](#6-커스텀-지오메트리-buffergeometry)

---

## 1. GLTF 모델 로딩

glTF는 Three.js 권장 3D 모델 포맷입니다.

```javascript
import { GLTFLoader } from 'three/addons/loaders/GLTFLoader.js';
import { DRACOLoader } from 'three/addons/loaders/DRACOLoader.js';

// DRACO 압축 지원 (선택적)
const dracoLoader = new DRACOLoader();
dracoLoader.setDecoderPath('https://www.gstatic.com/draco/versioned/decoders/1.5.6/');

const loader = new GLTFLoader();
loader.setDRACOLoader(dracoLoader);

loader.load(
  'models/robot.glb',
  (gltf) => {
    const model = gltf.scene;
    scene.add(model);

    // 그림자 설정
    model.traverse(child => {
      if (child.isMesh) {
        child.castShadow = true;
        child.receiveShadow = true;
      }
    });

    // 애니메이션 재생
    if (gltf.animations.length > 0) {
      const mixer = new THREE.AnimationMixer(model);
      const action = mixer.clipAction(gltf.animations[0]);
      action.play();
    }
  },
  (progress) => {
    console.log(`${(progress.loaded / progress.total * 100).toFixed(0)}% 로드됨`);
  },
  (error) => {
    console.error('로드 실패:', error);
  }
);

// 애니메이션 루프에서 믹서 업데이트
const clock = new THREE.Clock();
function animate() {
  const delta = clock.getDelta();
  mixer?.update(delta);
  renderer.render(scene, camera);
  requestAnimationFrame(animate);
}
```

---

## 2. 마우스 피킹 (Raycasting)

마우스 위치에서 광선을 쏴 3D 오브젝트를 선택합니다.

```javascript
const raycaster = new THREE.Raycaster();
const mouse = new THREE.Vector2();

function onMouseClick(event) {
  // 마우스 좌표 → 정규화된 좌표 (-1 ~ 1)
  const rect = renderer.domElement.getBoundingClientRect();
  mouse.x = ((event.clientX - rect.left) / rect.width)  * 2 - 1;
  mouse.y = -((event.clientY - rect.top)  / rect.height) * 2 + 1;

  // 카메라로부터 광선 설정
  raycaster.setFromCamera(mouse, camera);

  // 교차 오브젝트 찾기
  const intersects = raycaster.intersectObjects(scene.children, true);

  if (intersects.length > 0) {
    const hit = intersects[0]; // 가장 가까운 것

    console.log('클릭된 오브젝트:', hit.object);
    console.log('교차 지점:', hit.point);
    console.log('거리:', hit.distance);
    console.log('UV 좌표:', hit.uv);

    // 오브젝트 강조
    hit.object.material.emissive?.set(0xff0000);
  }
}

canvas.addEventListener('click', onMouseClick);
```

### 호버 효과

```javascript
let hoveredObject = null;

function onMouseMove(event) {
  const rect = renderer.domElement.getBoundingClientRect();
  mouse.x = ((event.clientX - rect.left) / rect.width)  * 2 - 1;
  mouse.y = -((event.clientY - rect.top)  / rect.height) * 2 + 1;

  raycaster.setFromCamera(mouse, camera);
  const intersects = raycaster.intersectObjects(pickableObjects);

  // 이전 호버 해제
  if (hoveredObject) {
    hoveredObject.material.emissive.set(0x000000);
    hoveredObject = null;
  }

  if (intersects.length > 0) {
    hoveredObject = intersects[0].object;
    hoveredObject.material.emissive.set(0x444444);
    canvas.style.cursor = 'pointer';
  } else {
    canvas.style.cursor = 'auto';
  }
}
```

---

## 3. OrbitControls

마우스로 카메라를 회전/줌/이동:

```javascript
import { OrbitControls } from 'three/addons/controls/OrbitControls.js';

const controls = new OrbitControls(camera, renderer.domElement);

// 기본 설정
controls.target.set(0, 0, 0);  // 회전 중심
controls.enableDamping = true;  // 부드러운 감속
controls.dampingFactor = 0.05;
controls.minDistance = 2;       // 최소 줌 거리
controls.maxDistance = 100;     // 최대 줌 거리
controls.maxPolarAngle = Math.PI / 2; // 지면 아래 내려가지 않도록

// 특정 기능 비활성화
controls.enableZoom = false;
controls.enablePan = false;
controls.enableRotate = false;

// 매 프레임 업데이트 필요 (dampingFactor 사용 시)
function animate() {
  controls.update();
  renderer.render(scene, camera);
  requestAnimationFrame(animate);
}
```

---

## 4. 배경 / 스카이박스

### 단색 배경
```javascript
scene.background = new THREE.Color(0x87CEEB);
```

### 큐브맵 (스카이박스)
```javascript
const loader = new THREE.CubeTextureLoader();
const texture = loader.load([
  'px.jpg', 'nx.jpg',  // right, left
  'py.jpg', 'ny.jpg',  // top, bottom
  'pz.jpg', 'nz.jpg',  // front, back
]);
scene.background = texture;
scene.environment = texture; // 환경 반사에도 사용
```

### HDR 환경맵
```javascript
import { RGBELoader } from 'three/addons/loaders/RGBELoader.js';

const pmremGenerator = new THREE.PMREMGenerator(renderer);
const hdrLoader = new RGBELoader();

hdrLoader.load('environment.hdr', (texture) => {
  const envMap = pmremGenerator.fromEquirectangular(texture).texture;
  scene.background = envMap;
  scene.environment = envMap; // 모든 PBR 머티리얼에 반사 적용
  texture.dispose();
  pmremGenerator.dispose();
});
```

---

## 5. 포스트프로세싱

Three.js 애드온의 EffectComposer를 사용:

```javascript
import { EffectComposer } from 'three/addons/postprocessing/EffectComposer.js';
import { RenderPass } from 'three/addons/postprocessing/RenderPass.js';
import { UnrealBloomPass } from 'three/addons/postprocessing/UnrealBloomPass.js';
import { OutputPass } from 'three/addons/postprocessing/OutputPass.js';

const composer = new EffectComposer(renderer);

// 1. 씬 렌더
composer.addPass(new RenderPass(scene, camera));

// 2. 블룸 효과
const bloom = new UnrealBloomPass(
  new THREE.Vector2(window.innerWidth, window.innerHeight),
  1.5,   // strength
  0.4,   // radius
  0.85   // threshold
);
composer.addPass(bloom);

// 3. 출력 (색상 공간 보정)
composer.addPass(new OutputPass());

// 렌더 루프에서
function animate() {
  composer.render(); // renderer.render 대신 사용
  requestAnimationFrame(animate);
}

// 리사이즈 시
function onResize() {
  composer.setSize(w, h);
}
```

---

## 6. 커스텀 지오메트리 (BufferGeometry)

직접 버텍스 데이터를 정의해 지오메트리를 생성:

```javascript
const geometry = new THREE.BufferGeometry();

// 버텍스 위치 (3개씩 = x,y,z)
const positions = new Float32Array([
  0, 0, 0,    // 버텍스 0
  1, 0, 0,    // 버텍스 1
  0, 1, 0,    // 버텍스 2
]);

// 법선 벡터 (조명 계산에 필요)
const normals = new Float32Array([
  0, 0, 1,
  0, 0, 1,
  0, 0, 1,
]);

// UV 좌표 (텍스처 매핑)
const uvs = new Float32Array([
  0, 0,
  1, 0,
  0, 1,
]);

// 인덱스 (삼각형 정의)
const indices = new Uint16Array([0, 1, 2]);

geometry.setAttribute('position', new THREE.BufferAttribute(positions, 3));
geometry.setAttribute('normal',   new THREE.BufferAttribute(normals, 3));
geometry.setAttribute('uv',       new THREE.BufferAttribute(uvs, 2));
geometry.setIndex(new THREE.BufferAttribute(indices, 1));

const mesh = new THREE.Mesh(geometry, material);
```

---

## 예제 파일

- **[index.html](./index.html)** - 마우스 피킹 + 오브젝트 선택 강조 + OrbitControls

## 처음으로

- [01-basics](../01-basics/README.md) - 처음부터 다시 복습
