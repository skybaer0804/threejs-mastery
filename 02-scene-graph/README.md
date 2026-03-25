# 02. 씬 그래프 (Scene Graph)

> 계층적 오브젝트 구조를 이해하고 부모-자식 관계를 활용한 태양계를 만듭니다.

## 핵심 개념

### 씬 그래프란?

씬 그래프는 **노드의 계층 구조**입니다. 각 노드는 자신만의 로컬 공간을 나타내며, 부모에게 적용된 변환(위치, 회전, 크기)이 **자동으로 모든 자식에게 전파**됩니다.

```
scene
  └── solarSystem
        ├── sunMesh
        ├── earthOrbit
        │     ├── earthMesh
        │     └── moonOrbit
        │           └── moonMesh
        └── marsOrbit
              └── marsMesh
```

---

## 부모-자식 관계

### 변환 전파 원리

```javascript
const parent = new THREE.Object3D();
parent.position.x = 10;
parent.rotation.y = Math.PI / 2;

const child = new THREE.Mesh(geometry, material);
child.position.x = 3; // 부모 기준 로컬 좌표
parent.add(child);    // child는 부모의 변환을 상속

scene.add(parent);
// child의 월드 좌표 = 부모 변환 × 로컬 변환
```

### 잘못된 예 vs 올바른 예

```javascript
// ❌ 잘못된 방법: 지구를 태양의 자식으로 추가
//    태양의 scale(5x)이 지구 position에도 영향!
sunMesh.scale.set(5, 5, 5);
sunMesh.add(earthMesh); // earthMesh.position.x = 10 → 실제로는 50!

// ✅ 올바른 방법: 공전 궤도 오브젝트를 중간에 삽입
const earthOrbit = new THREE.Object3D();
earthOrbit.position.x = 10; // 태양으로부터 거리
solarSystem.add(earthOrbit);
earthOrbit.add(earthMesh);  // 지구는 궤도의 자식
```

---

## Object3D - 빈 컨테이너

지오메트리/머티리얼 없이 순수하게 변환만을 위한 노드:

```javascript
const solarSystem = new THREE.Object3D();
scene.add(solarSystem);

// 매 프레임 solarSystem을 회전 → 모든 자식이 공전
solarSystem.rotation.y += 0.01;
```

**사용 사례:**
- 공전 궤도 (earthOrbit, moonOrbit)
- 차량의 바퀴 피벗 포인트
- 캐릭터 뼈대의 관절

---

## 태양계 구조 예제

```javascript
const solarSystem = new THREE.Object3D();
scene.add(solarSystem);

// 태양
const sunMesh = new THREE.Mesh(sphereGeo, sunMat);
sunMesh.scale.set(5, 5, 5);
solarSystem.add(sunMesh);

// 지구 궤도 (공전용 빈 노드)
const earthOrbit = new THREE.Object3D();
earthOrbit.position.x = 10;
solarSystem.add(earthOrbit);

// 지구
const earthMesh = new THREE.Mesh(sphereGeo, earthMat);
earthOrbit.add(earthMesh);

// 달 궤도 (지구 기준 공전)
const moonOrbit = new THREE.Object3D();
moonOrbit.position.x = 2;
earthOrbit.add(moonOrbit);

// 달
const moonMesh = new THREE.Mesh(sphereGeo, moonMat);
moonMesh.scale.set(0.5, 0.5, 0.5);
moonOrbit.add(moonMesh);

// 매 프레임 회전 (자동으로 자식들도 공전)
function animate() {
  solarSystem.rotation.y += 0.01;  // 태양계 전체 회전
  earthOrbit.rotation.y  += 0.03;  // 지구 공전
  moonOrbit.rotation.y   += 0.07;  // 달 공전
}
```

---

## 실세계 활용 사례

### 자동차
```
car (부모)
  ├── body
  ├── wheel_FL (앞왼쪽 바퀴)
  ├── wheel_FR
  ├── wheel_RL
  └── wheel_RR
```
car를 이동하면 모든 바퀴가 자동으로 따라감

### 사람 캐릭터
```
body
  ├── head
  ├── arm_L
  │     ├── forearm_L
  │           └── hand_L
  │                 ├── finger_1 ~ finger_5
  └── arm_R
        └── ...
  ├── leg_L
  └── leg_R
```

---

## 씬 그래프의 장점

| 장점 | 설명 |
|------|------|
| 자동 변환 전파 | 부모 이동 → 자식 자동 이동, 직접 계산 불필요 |
| 직관적 계층 | 현실 세계의 오브젝트 관계 그대로 표현 |
| 애니메이션 단순화 | 복잡한 수식 없이 자연스러운 연동 동작 |
| 재사용성 | 하위 트리를 모듈로 재사용 가능 |

---

## 유용한 메서드

```javascript
// 월드 좌표 얻기
const worldPos = new THREE.Vector3();
mesh.getWorldPosition(worldPos);

// 월드 회전 얻기
const worldQuat = new THREE.Quaternion();
mesh.getWorldQuaternion(worldQuat);

// 자식 목록 순회
parent.children.forEach(child => { ... });

// 씬 전체 탐색
scene.traverse(obj => {
  if (obj.isMesh) {
    obj.castShadow = true;
  }
});
```

---

## 예제 파일

- **[index.html](./index.html)** - 태양계 시뮬레이션 (태양, 지구, 달, 화성)

## 다음 단계

- [03-materials](../03-materials/README.md) - 머티리얼의 종류와 특성
