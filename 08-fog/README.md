# 08. 안개 (Fog)

> 거리 기반의 안개 효과로 깊이감과 분위기를 연출합니다.

## 안개란?

안개는 카메라와의 거리에 따라 오브젝트가 특정 색상으로 점차 희미해지는 효과입니다. 무한한 공간을 자연스럽게 숨기고 분위기를 연출하는 데 사용됩니다.

---

## 안개 종류

### 1. Fog (선형 안개)

`near`와 `far` 사이에서 **선형적**으로 안개가 적용됩니다.

```javascript
const scene = new THREE.Scene();

const color = 0x87CEEB;  // 하늘색
const near  = 10;         // 이 거리부터 안개 시작
const far   = 100;        // 이 거리에서 완전히 안개

scene.fog = new THREE.Fog(color, near, far);
scene.background = new THREE.Color(color); // 배경색을 안개색과 일치!
```

**안개 강도 그래프:**
```
불투명도
1 |          ████████
  |        ██
  |      ██
  |    ██
  |  ██
0 |──────────────────── 거리
        near  far
```

**특징:**
- near 이전: 안개 없음 (완전히 선명)
- near ~ far: 선형 페이드
- far 이후: 완전히 안개색

### 2. FogExp2 (지수 안개)

거리에 따라 **지수적**으로 안개가 짙어집니다. 더 자연스러운 느낌.

```javascript
const scene = new THREE.Scene();

const color   = 0xFFFFFF;
const density = 0.05;  // 밀도가 높을수록 짧은 거리에서 안개 발생

scene.fog = new THREE.FogExp2(color, density);
scene.background = new THREE.Color(color);
```

**안개 강도 그래프:**
```
불투명도
1 |    ████████████████
  |  ██
  | █
  |█
  |█
0 |──────────────────── 거리
    (지수적으로 증가)
```

**특징:**
- near 파라미터 없음, 카메라 위치부터 서서히 시작
- 더 현실적인 안개/연기 느낌

---

## 필수 설정

> **중요:** 안개는 렌더링된 픽셀에 영향을 줍니다. 배경색을 안개색과 **반드시 일치**시켜야 자연스러운 결과가 나옵니다.

```javascript
// ❌ 배경색 불일치 → 오브젝트가 사라져도 검은 배경이 보임
scene.fog = new THREE.Fog(0xffffff, 10, 100);
// scene.background 설정 없음

// ✅ 배경색 일치
const fogColor = new THREE.Color(0x87CEEB);
scene.fog = new THREE.Fog(fogColor, 10, 100);
scene.background = fogColor;
```

---

## 머티리얼별 안개 제어

각 머티리얼은 안개를 개별적으로 켜고 끌 수 있습니다:

```javascript
// 안개 비활성화 (특정 오브젝트)
material.fog = false;

// 사용 예: 실내 오브젝트
const interiorMat = new THREE.MeshPhongMaterial({
  color: 0x88aaff,
  fog: false, // 안개 영향 받지 않음
});
```

**사용 사례:**
- 자동차 내부 (외부 안개가 내부에 적용되면 이상함)
- 하우스 인테리어
- UI 요소

---

## 안개 동적 변경

```javascript
// 안개 제거
scene.fog = null;

// 안개 색상 변경
scene.fog.color.set(0xff8800);
scene.background = scene.fog.color;

// 안개 파라미터 변경
if (scene.fog instanceof THREE.Fog) {
  scene.fog.near = 5;
  scene.fog.far  = 50;
} else if (scene.fog instanceof THREE.FogExp2) {
  scene.fog.density = 0.1;
}
```

---

## 활용 사례

| 효과 | 설정 |
|------|------|
| 맑은 낮 | Fog, near=200, far=1000, color=0x87CEEB |
| 흐린 날 | Fog, near=50, far=300, color=0xaabbcc |
| 짙은 안개 | FogExp2, density=0.05, color=0xcccccc |
| 어두운 밤 | Fog, near=10, far=50, color=0x111122 |
| 사막 열기 | FogExp2, density=0.02, color=0xffeecc |
| 수중 씬 | FogExp2, density=0.08, color=0x224488 |
| 공포 분위기 | Fog, near=5, far=20, color=0x111111 |

---

## 예제 파일

- **[index.html](./index.html)** - Fog vs FogExp2 비교, 실시간 파라미터 조정

## 다음 단계

- [09-render-targets](../09-render-targets/README.md) - 텍스처로 렌더링 (오프스크린)
