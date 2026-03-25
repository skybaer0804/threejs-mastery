# 09. 렌더 타겟 (Render Targets)

> 씬을 텍스처로 렌더링하는 오프스크린 렌더링 기법을 학습합니다.

## 렌더 타겟이란?

일반적으로 Three.js는 씬을 캔버스(화면)에 렌더링합니다. **렌더 타겟**을 사용하면 씬을 **텍스처(GPU 메모리)**에 렌더링할 수 있습니다.

이렇게 생성된 텍스처는 다른 메시의 머티리얼에 적용하거나, 포스트프로세싱에 활용할 수 있습니다.

---

## 기본 사용법

```javascript
// 1. 렌더 타겟 생성
const renderTarget = new THREE.WebGLRenderTarget(
  512,  // 너비 (픽셀)
  512,  // 높이 (픽셀)
  {
    minFilter: THREE.LinearFilter,
    magFilter: THREE.LinearFilter,
    format: THREE.RGBAFormat,
  }
);

// 2. 렌더 타겟의 텍스처를 머티리얼에 적용
const material = new THREE.MeshBasicMaterial({
  map: renderTarget.texture,
});

// 3. 렌더 루프에서 오프스크린 렌더링
function animate() {
  // 씬을 렌더 타겟에 렌더링
  renderer.setRenderTarget(renderTarget);
  renderer.render(offscreenScene, offscreenCamera);

  // 다시 화면에 렌더링 (null = 기본 화면)
  renderer.setRenderTarget(null);
  renderer.render(mainScene, mainCamera);

  requestAnimationFrame(animate);
}
```

---

## 활용 사례

### 1. 화면 속 화면 (TV, 모니터)

```javascript
// TV 화면에 다른 씬 렌더링
const tvTexture = new THREE.WebGLRenderTarget(512, 288);
const tvMat = new THREE.MeshBasicMaterial({ map: tvTexture.texture });
const tvScreen = new THREE.Mesh(new THREE.PlaneGeometry(16, 9), tvMat);
mainScene.add(tvScreen);

function animate() {
  // TV 화면에 보여줄 씬 렌더링
  renderer.setRenderTarget(tvTexture);
  renderer.render(tvScene, tvCamera);

  // 메인 씬 렌더링
  renderer.setRenderTarget(null);
  renderer.render(mainScene, mainCamera);
}
```

### 2. 거울 효과

```javascript
// 거울 평면에 반전된 씬 렌더링
const mirrorTarget = new THREE.WebGLRenderTarget(1024, 1024);
const mirrorMat = new THREE.MeshBasicMaterial({ map: mirrorTarget.texture });
const mirror = new THREE.Mesh(new THREE.PlaneGeometry(5, 5), mirrorMat);

// 거울 카메라: 반전된 시점에서 렌더링
const mirrorCamera = new THREE.PerspectiveCamera(75, 1, 0.1, 100);
```

### 3. 미니맵

```javascript
// 위에서 내려다본 미니맵
const minimapTarget = new THREE.WebGLRenderTarget(256, 256);
const topCamera = new THREE.OrthographicCamera(-50, 50, 50, -50, 0.1, 200);
topCamera.position.set(0, 100, 0);
topCamera.lookAt(0, 0, 0);

// 미니맵 UI에 렌더 타겟 텍스처 표시
```

### 4. 포스트프로세싱

```javascript
// 1패스: 씬을 텍스처로
renderer.setRenderTarget(renderTarget);
renderer.render(scene, camera);

// 2패스: 텍스처에 효과 적용 후 화면에 출력
postQuad.material.uniforms.tDiffuse.value = renderTarget.texture;
renderer.setRenderTarget(null);
renderer.render(postScene, postCamera);
```

### 5. 그림자 맵 (내부 동작)

Three.js의 그림자 시스템이 내부적으로 렌더 타겟을 사용합니다.

---

## WebGLRenderTarget 옵션

```javascript
const target = new THREE.WebGLRenderTarget(width, height, {
  // 텍스처 필터
  minFilter: THREE.LinearFilter,
  magFilter: THREE.LinearFilter,

  // 형식
  format: THREE.RGBAFormat,      // RGBA (기본)
  type: THREE.UnsignedByteType,  // 8bit per channel

  // 안티앨리어싱 (멀티샘플)
  samples: 4,  // MSAA (WebGL2 필요)

  // 깊이 버퍼
  depthBuffer: true,
  stencilBuffer: false,
});
```

---

## 중요 주의사항

### setRenderTarget 쌍 맞추기

```javascript
// ✅ 올바른 패턴
renderer.setRenderTarget(myTarget);
renderer.render(scene, camera);
renderer.setRenderTarget(null); // 반드시 null로 복원!

// ❌ 잘못된 패턴 (null 복원 없음)
renderer.setRenderTarget(myTarget);
renderer.render(scene, camera);
// 이후 렌더링도 계속 myTarget에 적용됨!
```

### 메모리 해제

```javascript
// 더 이상 사용하지 않을 때 반드시 해제
renderTarget.dispose();
```

### 크기 업데이트

```javascript
// 화면 크기 변경 시 렌더 타겟 크기도 업데이트
function onResize() {
  const w = canvas.clientWidth;
  const h = canvas.clientHeight;
  renderer.setSize(w, h, false);
  renderTarget.setSize(w, h);
}
```

---

## 예제 파일

- **[index.html](./index.html)** - 회전하는 큐브를 렌더 타겟으로 받아 다른 큐브 면에 표시

## 다음 단계

- [10-primitives](../10-primitives/README.md) - Three.js 내장 기본 도형들
