# 05. 조명 (Lights)

> Three.js의 6가지 조명 타입을 완전 정복하고 각 특성을 이해합니다.

## 조명의 중요성

조명은 3D 씬의 분위기와 사실감을 결정하는 핵심 요소입니다.
`MeshBasicMaterial`을 제외한 모든 조명 반응 머티리얼에 반드시 조명이 필요합니다.

> ⚠️ **성능 주의:** 조명을 추가할수록 렌더링이 느려집니다. 가능한 한 적은 수의 조명을 사용하세요.

---

## 조명 종류

### 1. AmbientLight (환경광)

모든 방향에서 균일하게 비추는 빛. 그림자 없음.

```javascript
const light = new THREE.AmbientLight(0xFFFFFF, 1);
scene.add(light);
```

- **특징:** 씬 전체가 균일하게 밝아짐. 방향 없음.
- **용도:** 완전히 어두운 영역 방지. 다른 조명과 함께 보조로 사용.
- **단독 사용 결과:** 평평하고 입체감 없는 씬

**색상 공식:** `최종색상 = 머티리얼색상 × 조명색상 × intensity`

### 2. HemisphereLight (반구광)

하늘(sky)과 땅(ground) 두 색상을 가진 환경광.

```javascript
const light = new THREE.HemisphereLight(
  0xB1E1FF, // 하늘 색상 (위에서 오는 빛)
  0xB97A20, // 땅 색상  (아래에서 오는 빛)
  1         // intensity
);
scene.add(light);
```

- **특징:** 위쪽 면은 하늘 색, 아래쪽 면은 땅 색 반영
- **용도:** 야외 씬에서 AmbientLight보다 자연스러운 환경광

### 3. DirectionalLight (방향광)

특정 방향으로 무한히 평행하게 비추는 빛. 태양 역할.

```javascript
const light = new THREE.DirectionalLight(0xFFFFFF, 1);
light.position.set(0, 10, 0);
light.target.position.set(-5, 0, 0); // 빛이 향하는 목표점
scene.add(light);
scene.add(light.target); // target도 씬에 추가 필요!

// 시각화 헬퍼
const helper = new THREE.DirectionalLightHelper(light);
scene.add(helper);
```

- **특징:** 모든 광선이 평행 (태양광처럼). 거리에 따른 감쇠 없음.
- **용도:** 태양, 원거리 빛, 씬 전체 조명

> **주의:** `light.target`을 씬에 추가하지 않으면 기본 위치인 (0,0,0)을 향함.

### 4. PointLight (점광)

한 점에서 모든 방향으로 발산하는 빛. 전구 역할.

```javascript
const light = new THREE.PointLight(
  0xFFFFFF, // 색상
  150,      // intensity
  50,       // distance (0이면 무한)
  2         // decay (감쇠율, 기본 2)
);
light.position.set(0, 5, 0);
scene.add(light);

const helper = new THREE.PointLightHelper(light);
scene.add(helper);
```

| 속성 | 설명 |
|------|------|
| `distance` | 0 = 무한, 양수 = 해당 거리에서 0으로 감쇠 |
| `decay` | 감쇠 속도. 물리적으로 정확한 값은 2 |

- **용도:** 전구, 횃불, 폭발, 조명 효과

### 5. SpotLight (스포트라이트)

원뿔 모양으로 특정 방향을 비추는 빛.

```javascript
const light = new THREE.SpotLight(0xFFFFFF, 150);
light.position.set(0, 10, 0);
scene.add(light);
scene.add(light.target); // target 씬에 추가 필요

light.angle   = THREE.MathUtils.degToRad(45); // 외부 콘 각도
light.penumbra = 0.5; // 내부/외부 콘 사이 부드러운 전환 (0~1)

const helper = new THREE.SpotLightHelper(light);
scene.add(helper);
```

| 속성 | 설명 |
|------|------|
| `angle` | 원뿔의 반각 (라디안). 최대 π/2 |
| `penumbra` | 0 = 날카로운 가장자리, 1 = 중심에서 가장자리까지 완전히 부드럽게 |

- **용도:** 무대 조명, 손전등, 자동차 헤드라이트, 선택된 오브젝트 강조

### 6. RectAreaLight (면광)

직사각형 면에서 방출되는 빛. 형광등, 창문 빛.

```javascript
import { RectAreaLightUniformsLib } from 'three/addons/lights/RectAreaLightUniformsLib.js';
import { RectAreaLightHelper } from 'three/addons/helpers/RectAreaLightHelper.js';

RectAreaLightUniformsLib.init(); // 반드시 초기화 필요!

const light = new THREE.RectAreaLight(0xFFFFFF, 5, 12, 4); // 색, 강도, 너비, 높이
light.position.set(0, 10, 0);
light.rotation.x = THREE.MathUtils.degToRad(-90); // 아래를 향함
scene.add(light);

// 헬퍼는 씬이 아닌 조명의 자식으로!
const helper = new RectAreaLightHelper(light);
light.add(helper); // ← scene.add(helper) 아님!
```

- **특징:** `MeshStandardMaterial` 또는 `MeshPhysicalMaterial`에서만 작동
- **용도:** 형광등, 창문, TV 화면, 면광원

---

## 조명 헬퍼 (시각화)

각 조명의 위치와 방향을 씬에서 시각화:

```javascript
const dirHelper  = new THREE.DirectionalLightHelper(dirLight);
const pointHelper = new THREE.PointLightHelper(pointLight);
const spotHelper  = new THREE.SpotLightHelper(spotLight);

// 조명 속성 변경 후 헬퍼 갱신
spotHelper.update();

// 그림자 카메라 시각화
const shadowHelper = new THREE.CameraHelper(dirLight.shadow.camera);
scene.add(shadowHelper);
```

---

## 조명 조합 권장 패턴

### 야외 씬
```javascript
// 하늘/땅 환경광 + 태양
const hemi = new THREE.HemisphereLight(0x87CEEB, 0x8B7355, 0.5);
const sun  = new THREE.DirectionalLight(0xFFF4D6, 1.5);
sun.position.set(10, 20, 10);
```

### 실내 씬
```javascript
// 약한 환경광 + 천장 점광
const ambient = new THREE.AmbientLight(0x222222, 1);
const ceiling = new THREE.PointLight(0xFFFFAA, 100, 20);
ceiling.position.set(0, 5, 0);
```

### 드라마틱 씬
```javascript
// 환경광 최소화 + 스포트라이트
const ambient = new THREE.AmbientLight(0x111111, 0.2);
const spot = new THREE.SpotLight(0xffffff, 200);
spot.angle = Math.PI / 8;
spot.penumbra = 0.3;
```

---

## intensity 단위 변환 (물리 기반)

Three.js r155+부터 물리 기반 조명 단위 사용:

| 조명 | 단위 | 실제 값 예시 |
|------|------|------------|
| DirectionalLight | lux (lx) | 태양 = 약 100,000 lx |
| PointLight | candela (cd) | 일반 전구 = 약 800 cd |
| SpotLight | candela (cd) | - |
| AmbientLight | lux | - |

```javascript
// 물리 단위를 쓰고 싶지 않다면
renderer.useLegacyLights = false; // 기본값
renderer.useLegacyLights = true;  // 예전 방식
```

---

## 예제 파일

- **[index.html](./index.html)** - 6가지 조명 타입 인터랙티브 비교

## 다음 단계

- [06-cameras](../06-cameras/README.md) - 카메라의 종류와 프러스텀
