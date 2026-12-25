# WebGL, Three.js & 3D Canvas Production Reference

Load when building or modifying Three.js, WebGL, or real-time Canvas experiences.

## Explicit Resource Disposal & Lifecycle Isolation
- **Never Recreate `WebGLRenderer` on State Toggles:** Keep `new THREE.WebGLRenderer()` inside a stable mount effect (`[]`) and update uniforms/materials reactively—or force a clean remount with `key={theme}`. Putting mutable UI state (like `isDark`) in the `WebGLRenderer` `useEffect` dependency array leaks asynchronous GPU contexts and hits browser context limits (`~8` Safari, `~16` Chrome).
- Dispose every geometry, material, texture (`material.map`, etc.), render target, and renderer inside component unmount cleanup, and cancel active animation frames:
  ```typescript
  useEffect(() => {
    // setup scene, geometry, material, texture, renderer...
    return () => {
      cancelAnimationFrame(animFrameId);
      window.removeEventListener('resize', onResize);
      geometry.dispose();
      material.dispose();
      texture?.dispose();
      renderer.dispose();
      renderer.forceContextLoss();
      renderer.domElement.remove();
    };
  }, []);
  ```
- Traverse loaded GLTF/group hierarchies on unmount to recursively dispose child meshes, material arrays, and all texture properties (`Object.values(mat)`)—calling `scene.clear()` alone does **not** free GPU VRAM and triggers WebGL Context Loss on Hot Reload or route changes.

## React Three Fiber (R3F) & AI 3D Asset Pipeline
- **R3F Frame-Loop Safety:** Mutate Three.js objects directly via `useRef` inside `useFrame`—never call `setState` at 60fps inside `useFrame`, never pair `useEffect` with manual `requestAnimationFrame`, memoize `new THREE.*Geometry`/`Material` with `useMemo` (disposing on unmount) + `<Instances>` for repeated meshes, and keep shared 3D state in Zustand slice subscriptions instead of React Context.
- **Compress 3D Assets (`<= 8 MB`):** Never ship raw AI-generated GLB meshes (~25 MB); optimize meshes via `meshoptimizer` (SIMD byte-stream decode, avoiding main-thread Draco WASM stalls) and convert textures to WebP.

## Mobile GPU & Frame-Rate Safety
- Cap device pixel ratio to avoid thermal throttling on 3x/4x mobile screens:
  ```typescript
  renderer.setPixelRatio(Math.min(window.devicePixelRatio, 1.5));
  ```
- Pause or throttle the render loop when the canvas is off-screen (`IntersectionObserver`) or the tab is hidden (`document.visibilityState === 'hidden'`).
- Provide a lightweight 2D fallback or reduced-motion path for `prefers-reduced-motion` and WebGL context loss.
