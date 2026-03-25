# 07. 그림자 (Shadows)

> Three.js의 실시간 그림자 맵 시스템을 이해하고 올바르게 설정합니다.

## 그림자의 종류

### 1. 가짜 그림자 (Fake Shadows) - 고성능

```javascript
// 둥근 그림자 텍스처를 오브젝트 아래에 배치
const shadowTexture = loader.load('roundshadow.png');
const shadowMat = new THREE.MeshBasicMaterial({
  map: shadowTexture,
  transparent: true,
  depthWrite: false,  // 다른 그림자와 겹칠 때 필요
});
const shadowPlane = new THREE.Mesh(
  new THREE.PlaneGeometry(1, 1),
  shadowMat
);
```

- **장점:** 추가 렌더 패스 없음, 매우 빠름
- **단점:** 지면 모양에 맞지 않음, 부정확
- **사용 예:** 모바일 게임, 간단한 씬

### 2. 그림자 맵 (Shadow Maps) - Three.js 기본

Three.js는 각 그림자 조명의 시점에서 씬을 렌더링해 그림자 맵을 생성합니다.

**성능 비용:**
- N개 오브젝트 + M개 그림자 조명 → **M+1번 렌더링**
- PointLight → 6번 (모든 방향)
- DirectionalLight / SpotLight → 1번

---

## 기본 설정

### 3단계 설정

```javascript
// 1. 렌더러에서 그림자 활성화
renderer.shadowMap.enabled = true;

// 2. 조명이 그림자를 드리우도록 설정
directionalLight.castShadow = true;

// 3. 메시의 그림자 송수신 설정
mesh.castShadow    = true; // 이 메시가 그림자를 드림
mesh.receiveShadow = true; // 이 메시가 그림자를 받음
```

### 그림자를 지원하는 조명

| 조명 | 그림자 카메라 | 특성 |
|------|------------|------|
| DirectionalLight | OrthographicCamera | 가장 효율적, 병렬 광선 |
| SpotLight | PerspectiveCamera | 원뿔 형태 그림자 |
| PointLight | 6x CubeCamera | 가장 비쌈 (6번 렌더) |

> **AmbientLight, HemisphereLight, RectAreaLight는 그림자 미지원**

---

## 그림자 카메라 설정

그림자 맵은 조명의 시점에서 렌더링됩니다. **그림자 카메라의 범위**가 그림자 품질에 직접 영향을 미칩니다.

### DirectionalLight 그림자 카메라

```javascript
const light = new THREE.DirectionalLight(0xffffff, 1);
light.castShadow = true;

// 그림자 카메라 범위 설정 (씬에 맞게 최소화)
light.shadow.camera.left   = -50;
light.shadow.camera.right  =  50;
light.shadow.camera.top    =  50;
light.shadow.camera.bottom = -50;
light.shadow.camera.near   = 0.5;
light.shadow.camera.far    = 500;

// 그림자 해상도 (높을수록 선명하지만 느려짐)
light.shadow.mapSize.width  = 2048;
light.shadow.mapSize.height = 2048;

// 시각화
const helper = new THREE.CameraHelper(light.shadow.camera);
scene.add(helper);
```

### SpotLight 그림자 카메라

```javascript
const spot = new THREE.SpotLight(0xffffff, 200);
spot.castShadow = true;
spot.angle = Math.PI / 6;

// SpotLight는 fov가 angle에 연동됨
spot.shadow.camera.near = 1;
spot.shadow.camera.far  = 50;
spot.shadow.mapSize.set(1024, 1024);
```

---

## 그림자 품질 vs 성능

### 해상도

```javascript
// 낮은 해상도 → 빠름, 계단 현상
light.shadow.mapSize.set(512, 512);

// 높은 해상도 → 느림, 선명
light.shadow.mapSize.set(4096, 4096);

// 최대값 확인
console.log(renderer.capabilities.maxTextureSize); // 일반적으로 16384
```

### 그림자 맵 타입

```javascript
// THREE.BasicShadowMap - 가장 빠름, 계단 현상 있음
// THREE.PCFShadowMap - 기본값, PCF 필터링으로 부드러운 가장자리
// THREE.PCFSoftShadowMap - 더 부드러운 가장자리, 느림
// THREE.VSMShadowMap - VSM, 특정 상황에서 번짐(bleeding) 발생

renderer.shadowMap.type = THREE.PCFSoftShadowMap;
```

### 그림자 바이어스 (그림자 여드름 제거)

```javascript
// 셀프-셰도잉 아티팩트(shadow acne) 제거
light.shadow.bias = -0.001;          // 음수 값으로 조정
light.shadow.normalBias = 0.02;      // 일반적으로 이것이 더 효과적
```

---

## 최적화 팁

```javascript
// 1. 그림자 카메라 범위를 씬에 딱 맞게 최소화
//    → 같은 해상도에서 더 선명한 그림자

// 2. 그림자를 드리우는 조명 수 최소화
//    → 가능하면 DirectionalLight 1개만 사용

// 3. castShadow / receiveShadow를 필요한 메시에만 설정
mesh.castShadow    = true;
mesh.receiveShadow = false; // 바닥이 아닌 오브젝트는 receiveShadow 불필요

// 4. 정적 씬에는 lightmap / AO map 사용 (베이크된 그림자)
//    → 런타임 연산 없음

// 5. 해상도를 최대한 낮게 유지
light.shadow.mapSize.set(512, 512); // 가능하면 낮게
```

---

## 그림자 시각화

```javascript
// 그림자 카메라 범위 시각화
const shadowCameraHelper = new THREE.CameraHelper(light.shadow.camera);
scene.add(shadowCameraHelper);

// 그림자 맵 직접 확인 (디버깅)
// renderer.debug.checkShaderErrors = true;
```

---

## 예제 파일

- **[index.html](./index.html)** - 그림자 설정 실시간 조정 (mapSize, bias, 카메라 범위)

## 다음 단계

- [08-fog](../08-fog/README.md) - 거리 기반 안개 효과
