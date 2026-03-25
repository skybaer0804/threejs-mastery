# 03. 머티리얼 (Materials)

> 표면의 시각적 특성을 정의하는 머티리얼의 종류와 속성을 학습합니다.

## 머티리얼이란?

머티리얼은 3D 오브젝트의 **표면이 어떻게 보일지**를 결정합니다. 색상, 광택, 투명도, 발광, 텍스처 등을 제어합니다.

---

## 머티리얼 종류 (빠른 순 → 느린 순)

### 1. MeshBasicMaterial
조명의 영향을 받지 않습니다. 항상 동일한 색상으로 렌더링됩니다.

```javascript
const mat = new THREE.MeshBasicMaterial({ color: 0xff0000 });
```

**용도:** 조명 계산이 불필요한 UI 요소, 와이어프레임, 디버그용

### 2. MeshLambertMaterial
버텍스(꼭짓점) 단위로 조명을 계산합니다.

```javascript
const mat = new THREE.MeshLambertMaterial({ color: 0x44aa88 });
```

**용도:** 낮은 폴리곤 모델, 모바일 최적화

### 3. MeshPhongMaterial
픽셀 단위로 조명을 계산하며, 정반사(specular highlights)를 지원합니다.

```javascript
const mat = new THREE.MeshPhongMaterial({
  color: 0x44aa88,     // 기본 색상
  emissive: 0x002244,  // 자발광 색상 (조명 없이도 발광)
  specular: 0xffffff,  // 정반사 색상
  shininess: 100,      // 광택 강도 (기본값: 30)
  flatShading: false,  // true면 면마다 평평하게 음영
});
```

### 4. MeshToonMaterial
Phong과 유사하지만 그라디언트 맵을 사용해 만화 스타일의 음영을 표현합니다.

```javascript
const mat = new THREE.MeshToonMaterial({ color: 0x44aa88 });
```

### 5. MeshStandardMaterial (권장 - PBR)
물리 기반 렌더링(PBR). `roughness`와 `metalness`로 재질을 표현합니다.

```javascript
const mat = new THREE.MeshStandardMaterial({
  color: 0xffffff,
  roughness: 0.5,  // 0=완전 매끄러움, 1=완전 거침
  metalness: 0.0,  // 0=비금속, 1=금속
});
```

| roughness / metalness | 결과 |
|----------------------|------|
| roughness=0, metalness=0 | 유리 느낌 |
| roughness=1, metalness=0 | 고무, 플라스틱 |
| roughness=0, metalness=1 | 거울 금속 |
| roughness=0.5, metalness=0.8 | 헤어라인 금속 |

### 6. MeshPhysicalMaterial (고급 PBR)
MeshStandardMaterial을 확장한 고급 재질.

```javascript
const mat = new THREE.MeshPhysicalMaterial({
  roughness: 0.1,
  metalness: 0.0,
  clearcoat: 1.0,         // 클리어코트 강도 (자동차 광택)
  clearcoatRoughness: 0.1,
  transmission: 1.0,      // 투과율 (유리)
  ior: 1.5,               // 굴절률
  thickness: 0.5,
});
```

### 특수 머티리얼

| 머티리얼 | 용도 |
|---------|------|
| `MeshNormalMaterial` | 법선 벡터를 색상으로 시각화 (디버그) |
| `MeshDepthMaterial` | 깊이값을 회색조로 표현 |
| `MeshDistanceMaterial` | PointLight 그림자에 사용 |
| `ShadowMaterial` | 그림자만 표시 (투명 바닥) |
| `ShaderMaterial` | 커스텀 GLSL 쉐이더 |
| `RawShaderMaterial` | ShaderMaterial에서 자동 삽입 코드 없음 |

---

## 공통 속성

```javascript
const mat = new THREE.MeshStandardMaterial({
  color: 0xffffff,        // 기본 색상 (또는 'white', '#fff')
  opacity: 0.8,           // 투명도 (transparent: true 필수)
  transparent: true,      // 투명 처리 활성화
  side: THREE.FrontSide,  // 렌더링 면: FrontSide, BackSide, DoubleSide
  wireframe: false,       // 와이어프레임 모드
  visible: true,          // 렌더링 여부
  fog: true,              // 안개 적용 여부
});
```

### side 속성

```javascript
// 기본값: FrontSide (앞면만)
material.side = THREE.FrontSide;

// BackSide: 뒷면만 (안쪽 표면)
material.side = THREE.BackSide;

// DoubleSide: 양면 (성능 저하)
material.side = THREE.DoubleSide;
```

---

## 색상 설정 방법

```javascript
// 생성 시
const mat = new THREE.MeshPhongMaterial({ color: 0xff0000 });

// 나중에 변경
mat.color.set(0x00ff00);          // hex
mat.color.set('#00ff00');          // CSS 문자열
mat.color.set('green');            // CSS 색상명
mat.color.setHSL(0.3, 1.0, 0.5); // HSL
mat.color.setRGB(0, 1, 0);        // RGB (0~1)
```

---

## needsUpdate

특정 속성 변경 후 Three.js에 알려야 합니다:

```javascript
// flatShading 변경 시
material.flatShading = true;
material.needsUpdate = true; // ← 필수!

// 텍스처 유무 전환 시
material.map = someTexture;
material.needsUpdate = true;
```

---

## 성능 가이드

| 상황 | 권장 머티리얼 |
|------|------------|
| 모바일 / 저사양 | MeshLambertMaterial |
| 일반적인 씬 | MeshPhongMaterial |
| 사실적인 표현 | MeshStandardMaterial |
| 극사실적 표현 | MeshPhysicalMaterial |
| 항상 같은 색상 | MeshBasicMaterial |

---

## 예제 파일

- **[index.html](./index.html)** - 모든 머티리얼 종류 비교 + 실시간 파라미터 조작

## 다음 단계

- [04-textures](../04-textures/README.md) - 텍스처로 표면 디테일 추가
