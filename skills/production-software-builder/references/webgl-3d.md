# WebGL, Three.js & 3D Canvas Production Reference

Load when building or modifying Three.js, WebGL, or real-time Canvas experiences.

## Explicit Resource Disposal
- Dispose every geometry, material, texture, render target, and renderer inside component unmount cleanup, and cancel active animation frames:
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
- Traverse loaded GLTF/group hierarchies on unmount to dispose child meshes and materials recursively.

## Mobile GPU & Frame-Rate Safety
- Cap device pixel ratio to avoid thermal throttling on 3x/4x mobile screens:
  ```typescript
  renderer.setPixelRatio(Math.min(window.devicePixelRatio, 1.5));
  ```
- Pause or throttle the render loop when the canvas is off-screen (`IntersectionObserver`) or the tab is hidden (`document.visibilityState === 'hidden'`).
- Provide a lightweight 2D fallback or reduced-motion path for `prefers-reduced-motion` and WebGL context loss.
