# 10. 기본 도형 (Primitives)

> Three.js에 내장된 기본 지오메트리의 종류와 파라미터를 학습합니다.

## 지오메트리란?

지오메트리는 3D 형태의 **버텍스(꼭짓점), 엣지(모서리), 면(face)** 데이터를 정의합니다. Three.js는 다양한 내장 지오메트리를 제공합니다.

---

## 기본 도형 목록

### BoxGeometry (박스)

```javascript
new THREE.BoxGeometry(
  width,          // 너비
  height,         // 높이
  depth,          // 깊이
  widthSegments,  // 너비 분할 수 (기본: 1)
  heightSegments, // 높이 분할 수 (기본: 1)
  depthSegments   // 깊이 분할 수 (기본: 1)
)
```

### SphereGeometry (구체)

```javascript
new THREE.SphereGeometry(
  radius,          // 반지름
  widthSegments,   // 수평 분할 (최소 3, 기본: 32)
  heightSegments,  // 수직 분할 (최소 2, 기본: 16)
  phiStart,        // 수평 시작 각도 (기본: 0)
  phiLength,       // 수평 각도 범위 (기본: 2π)
  thetaStart,      // 수직 시작 각도 (기본: 0)
  thetaLength      // 수직 각도 범위 (기본: π)
)
```

> 세그먼트 수가 많을수록 둥글게 보이지만 폴리곤이 증가

### CylinderGeometry (원통)

```javascript
new THREE.CylinderGeometry(
  radiusTop,      // 위 반지름
  radiusBottom,   // 아래 반지름
  height,         // 높이
  radialSegments, // 원 분할 수
  heightSegments, // 높이 분할 수
  openEnded,      // 끝 면 열기 여부 (기본: false)
  thetaStart,     // 시작 각도
  thetaLength     // 각도 범위
)
// radiusTop=0 → 원뿔 (ConeGeometry와 동일)
```

### ConeGeometry (원뿔)

```javascript
new THREE.ConeGeometry(
  radius,         // 밑면 반지름
  height,         // 높이
  radialSegments, // 원 분할 수
  heightSegments, // 높이 분할 수
  openEnded,      // 밑면 열기 여부
  thetaStart,
  thetaLength
)
```

### TorusGeometry (도넛)

```javascript
new THREE.TorusGeometry(
  radius,          // 도넛 반지름 (중심에서 튜브 중심까지)
  tube,            // 튜브 반지름
  radialSegments,  // 튜브 분할 수
  tubularSegments, // 튜브를 따른 분할 수
  arc              // 호 각도 (기본: 2π)
)
```

### TorusKnotGeometry (꼬인 도넛)

```javascript
new THREE.TorusKnotGeometry(
  radius,          // 전체 반지름
  tube,            // 튜브 반지름
  tubularSegments, // 분할 수
  radialSegments,  // 방사 분할 수
  p,               // 회전 수 (기본: 2)
  q                // 꼬임 수 (기본: 3)
)
```

### PlaneGeometry (평면)

```javascript
new THREE.PlaneGeometry(
  width,          // 너비
  height,         // 높이
  widthSegments,  // 너비 분할
  heightSegments  // 높이 분할
)
// 기본: XY 평면, 바닥으로 쓰려면 rotation.x = -Math.PI / 2
```

### CircleGeometry (원)

```javascript
new THREE.CircleGeometry(
  radius,    // 반지름
  segments,  // 분할 수 (클수록 원에 가까움)
  thetaStart,
  thetaLength
)
```

### RingGeometry (링)

```javascript
new THREE.RingGeometry(
  innerRadius, // 안쪽 반지름
  outerRadius, // 바깥 반지름
  thetaSegments,
  phiSegments,
  thetaStart,
  thetaLength
)
```

### DodecahedronGeometry (12면체)

```javascript
new THREE.DodecahedronGeometry(radius, detail);
```

### IcosahedronGeometry (20면체)

```javascript
new THREE.IcosahedronGeometry(radius, detail);
// detail=0: 20면체
// detail=1: 80면체 (구에 가까워짐)
```

### OctahedronGeometry (8면체)

```javascript
new THREE.OctahedronGeometry(radius, detail);
```

### TetrahedronGeometry (4면체)

```javascript
new THREE.TetrahedronGeometry(radius, detail);
```

### LatheGeometry (회전체)

2D 윤곽을 Y축으로 회전시켜 회전 대칭 형태 생성:

```javascript
const points = [
  new THREE.Vector2(0, 0),
  new THREE.Vector2(1, 1),
  new THREE.Vector2(0.5, 2),
  new THREE.Vector2(0.8, 3),
  new THREE.Vector2(0, 4),
];

new THREE.LatheGeometry(
  points,     // 윤곽 점들
  segments,   // 회전 분할 수
  phiStart,   // 시작 각도
  phiLength   // 회전 각도
)
// 사용 예: 꽃병, 항아리, 도자기
```

### ExtrudeGeometry (돌출)

2D 형태를 3D로 돌출:

```javascript
const shape = new THREE.Shape();
shape.moveTo(0, 0);
shape.lineTo(1, 0);
shape.lineTo(0.5, 1);
shape.closePath();

new THREE.ExtrudeGeometry(shape, {
  steps: 2,         // 돌출 방향 분할
  depth: 0.5,       // 돌출 깊이
  bevelEnabled: true,
  bevelThickness: 0.1,
  bevelSize: 0.1,
  bevelSegments: 3,
})
```

### TubeGeometry (튜브)

경로를 따라 튜브 생성:

```javascript
const path = new THREE.CatmullRomCurve3([
  new THREE.Vector3(-2, 0, 0),
  new THREE.Vector3(0, 2, 0),
  new THREE.Vector3(2, 0, 0),
]);

new THREE.TubeGeometry(
  path,           // 경로 곡선
  tubularSegments, // 경로 방향 분할
  radius,          // 튜브 반지름
  radialSegments,  // 원 분할
  closed           // 닫힘 여부
)
```

---

## 세그먼트와 품질

세그먼트가 많을수록 부드럽지만 폴리곤 수가 증가합니다:

```javascript
// 저 폴리곤 (빠름)
new THREE.SphereGeometry(1, 8, 6)   // 48 삼각형

// 고 폴리곤 (부드러움)
new THREE.SphereGeometry(1, 32, 32) // 1984 삼각형
```

---

## 지오메트리 재사용

같은 지오메트리를 여러 메시에 재사용해 메모리를 절약합니다:

```javascript
const geo = new THREE.BoxGeometry(1, 1, 1);

// 같은 지오메트리, 다른 머티리얼
const mesh1 = new THREE.Mesh(geo, mat1);
const mesh2 = new THREE.Mesh(geo, mat2);
const mesh3 = new THREE.Mesh(geo, mat3);
```

---

## 와이어프레임으로 확인

```javascript
const mat = new THREE.MeshBasicMaterial({
  color: 0x00ff00,
  wireframe: true, // 와이어프레임 모드
});
```

---

## 예제 파일

- **[index.html](./index.html)** - 모든 내장 지오메트리 전시

## 다음 단계

- [11-optimization](../11-optimization/README.md) - 성능 최적화 기법
