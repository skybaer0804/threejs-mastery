# 04. 텍스처 (Textures)

> 이미지를 3D 표면에 매핑하는 텍스처 로딩, 필터링, 래핑 방법을 학습합니다.

## 핵심 개념

### 텍스처란?

텍스처는 3D 메시의 표면에 입히는 이미지입니다. 머티리얼의 다양한 채널(색상, 거칠기, 법선 등)에 적용할 수 있습니다.

---

## 텍스처 로딩

### 기본 로딩 (비동기)

```javascript
const loader = new THREE.TextureLoader();
const texture = loader.load('images/wall.jpg');
texture.colorSpace = THREE.SRGBColorSpace; // 색상 텍스처에 필수

const material = new THREE.MeshBasicMaterial({ map: texture });
```

텍스처는 **비동기로 로드**됩니다. 로드 완료 전에도 씬은 렌더링되지만, 텍스처가 없는 상태로 표시됩니다.

### 로드 완료 후 처리

```javascript
const loader = new THREE.TextureLoader();
loader.load('images/wall.jpg', (texture) => {
  texture.colorSpace = THREE.SRGBColorSpace;
  const material = new THREE.MeshBasicMaterial({ map: texture });
  const mesh = new THREE.Mesh(geometry, material);
  scene.add(mesh);
});
```

### 다중 텍스처 로딩 (LoadingManager)

```javascript
const manager = new THREE.LoadingManager();
const loader = new THREE.TextureLoader(manager);

const textures = {
  diffuse:  loader.load('images/diffuse.jpg'),
  normal:   loader.load('images/normal.jpg'),
  roughness: loader.load('images/roughness.jpg'),
};

manager.onLoad = () => {
  console.log('모든 텍스처 로드 완료!');
  // 이제 씬 구성
};

manager.onProgress = (url, loaded, total) => {
  console.log(`${loaded}/${total} 로드 중: ${url}`);
};

manager.onError = (url) => {
  console.error(`로드 실패: ${url}`);
};
```

---

## 텍스처 채널 (머티리얼 종류별)

### MeshStandardMaterial의 텍스처 채널

```javascript
const material = new THREE.MeshStandardMaterial({
  map:              diffuseTexture,      // 기본 색상 (albedo)
  normalMap:        normalTexture,       // 표면 요철 (법선 맵)
  roughnessMap:     roughnessTexture,    // 거칠기 맵
  metalnessMap:     metalnessTexture,    // 금속성 맵
  aoMap:            aoTexture,           // 환경 차폐(Ambient Occlusion)
  emissiveMap:      emissiveTexture,     // 발광 맵
  displacementMap:  dispTexture,         // 버텍스 변위 맵
  envMap:           envTexture,          // 환경 반사 맵
});
```

---

## 텍스처 필터링

### 확대 필터 (magFilter)
텍스처가 실제 해상도보다 크게 표시될 때:

```javascript
texture.magFilter = THREE.NearestFilter; // 픽셀화 (레트로 스타일)
texture.magFilter = THREE.LinearFilter;  // 부드러운 보간 (기본값)
```

### 축소 필터 (minFilter)
텍스처가 실제 해상도보다 작게 표시될 때 (6가지 옵션):

```javascript
texture.minFilter = THREE.NearestFilter;
texture.minFilter = THREE.LinearFilter;
texture.minFilter = THREE.NearestMipmapNearestFilter;  // 성능 최적
texture.minFilter = THREE.NearestMipmapLinearFilter;
texture.minFilter = THREE.LinearMipmapNearestFilter;
texture.minFilter = THREE.LinearMipmapLinearFilter;    // 최고 품질 (기본값)
```

### 밉맵(Mipmap)이란?

밉맵은 원본 텍스처의 절반 크기 버전들을 미리 생성해 두는 기법입니다:
- `512×512` → `256×256` → `128×128` → ... → `1×1`
- 멀리 있는 표면에 작은 텍스처를 사용 → **성능 향상 + 깜빡임 방지**
- Three.js는 기본적으로 밉맵을 자동 생성

---

## 텍스처 래핑 (Wrapping)

UV 좌표가 0~1 범위를 벗어났을 때의 처리 방식:

```javascript
// 가장자리 픽셀로 채움 (기본값)
texture.wrapS = THREE.ClampToEdgeWrapping;
texture.wrapT = THREE.ClampToEdgeWrapping;

// 반복 타일링
texture.wrapS = THREE.RepeatWrapping;
texture.wrapT = THREE.RepeatWrapping;
texture.repeat.set(4, 2); // 가로 4번, 세로 2번 반복

// 거울 반복
texture.wrapS = THREE.MirroredRepeatWrapping;
texture.wrapT = THREE.MirroredRepeatWrapping;
```

---

## 텍스처 변환

```javascript
// 반복 (repeat)
texture.repeat.set(3, 3);

// 오프셋 (offset) - UV 단위 (1 = 텍스처 전체 크기)
texture.offset.set(0.5, 0.25);

// 회전 (rotation) - 라디안
texture.center.set(0.5, 0.5); // 회전 중심점
texture.rotation = Math.PI / 4; // 45도

// 변경 후 적용
texture.needsUpdate = true;
```

---

## 메모리 주의사항

> **중요:** 텍스처 메모리 = `width × height × 4 × 1.33` bytes

- 3024 × 3761 px 이미지 → **약 60MB GPU 메모리** 사용 (JPG 파일 크기와 무관!)
- 텍스처는 **파일 크기가 아닌 해상도**가 메모리를 결정
- 적절한 해상도를 사용하고, 2의 거듭제곱 크기 권장 (256, 512, 1024, 2048...)

---

## CORS 주의사항

다른 도메인의 이미지를 사용하려면 해당 서버에서 CORS 헤더가 필요합니다:
- ✅ 허용: 로컬 파일, CORS 헤더 있는 서버
- ❌ 거부: CORS 헤더 없는 외부 이미지

---

## 예제 파일

- **[index.html](./index.html)** - 텍스처 로딩, 래핑, 필터링 비교 예제

## 다음 단계

- [05-lights](../05-lights/README.md) - 조명의 종류와 특성
