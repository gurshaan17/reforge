# Performance and resilience

Smoothness and fast access are part of the premium impression. Set targets before choosing the scene, then measure.

## Starting budgets

These are planning targets, not guarantees. Adjust them to the audience and explain exceptions.

| Area | Target |
| --- | --- |
| Main content | LCP within 2.5 s, INP within 200 ms, CLS within 0.1 at the 75th percentile |
| Initial 3D download | About 2 MB on phones and 4 MB on desktop, including decoders and textures |
| Draw calls | Low hundreds or fewer in view |
| Pixel ratio | Capped by total pixels, often 1–1.5 on phones and up to 2 on desktop |
| Frame time | About 16.7 ms on capable devices; stable reduced quality on modest ones |
| Idle cost | No continuous rendering when nothing changes |

## Load in layers

1. HTML, critical styles, copy, action, and sized still image.
2. Interface code needed for navigation and buying.
3. Scene code and the first model when the hero is visible. Defer lower scenes until they approach.
4. Extra detail, alternative materials, and sound on demand.

Keep the still visible until the first complete WebGL frame. Match its framing, then crossfade briefly. Do not preload everything behind a percentage counter. If the user acts first, honour that action immediately.

## Render on demand

React Three Fiber supports `frameloop="demand"` and `invalidate()`. In plain Three.js, use one controlled loop:

```js
import * as THREE from 'three'

export async function mountScene(canvas, { signal, build, onReady, onFallback }) {
  if (signal.aborted) return null

  let renderer
  try {
    renderer = new THREE.WebGLRenderer({ canvas, alpha: true, antialias: true })
  } catch {
    onFallback()
    return null
  }

  const scene = new THREE.Scene()
  const camera = new THREE.PerspectiveCamera(28, 1, 0.1, 100)
  let content
  let frame = 0
  let last = 0
  let ready = false
  let visible = true
  let lost = false
  let disposed = false

  const invalidate = () => {
    if (ready && visible && !lost && !disposed && !frame) {
      frame = requestAnimationFrame(render)
    }
  }

  function render(now) {
    frame = 0
    const delta = last ? Math.min((now - last) / 1000, 0.05) : 1 / 60
    const moving = content.update(delta)
    renderer.render(scene, camera)
    last = moving ? now : 0
    if (moving) invalidate()
  }

  function resize() {
    const width = canvas.clientWidth
    const height = canvas.clientHeight
    if (!width || !height) return
    const phone = matchMedia('(pointer: coarse)').matches
    const pixels = phone ? 1_200_000 : 3_000_000
    const ratio = Math.min(devicePixelRatio, phone ? 1.5 : 2, Math.sqrt(pixels / (width * height)))
    renderer.setPixelRatio(ratio)
    renderer.setSize(width, height, false)
    camera.aspect = width / height
    content?.resize?.(width, height)
    camera.updateProjectionMatrix()
    invalidate()
  }

  const sizes = new ResizeObserver(resize)
  const visibility = new IntersectionObserver(([entry]) => {
    visible = entry.isIntersecting
    last = 0
    invalidate()
  })
  const onLost = event => {
    event.preventDefault()
    lost = true
    onFallback()
  }
  const onRestored = () => {
    lost = false
    last = 0
    if (ready) onReady()
    invalidate()
  }

  function dispose() {
    if (disposed) return
    disposed = true
    cancelAnimationFrame(frame)
    sizes.disconnect()
    visibility.disconnect()
    canvas.removeEventListener('webglcontextlost', onLost)
    canvas.removeEventListener('webglcontextrestored', onRestored)
    signal.removeEventListener('abort', dispose)
    content?.dispose()
    renderer.dispose()
  }

  canvas.addEventListener('webglcontextlost', onLost)
  canvas.addEventListener('webglcontextrestored', onRestored)
  signal.addEventListener('abort', dispose, { once: true })

  try {
    content = await build({ scene, camera, renderer, invalidate, signal })
    if (disposed) {
      content.dispose()
      return null
    }
    resize()
    await renderer.compileAsync(scene, camera)
    if (disposed) return null
    ready = true
    content.update(0)
    if (!lost) {
      renderer.render(scene, camera)
      onReady()
    }
    sizes.observe(canvas)
    visibility.observe(canvas)
    return { invalidate, dispose }
  } catch {
    const aborted = signal.aborted
    dispose()
    if (!aborted) onFallback()
    return null
  }
}
```

`build` returns `update(delta)`, which reports whether motion continues, plus `dispose()` and optionally `resize(width, height)`. It must clean up partial work if it throws or the signal aborts. Size the canvas with CSS. `onReady` hides the still and `onFallback` restores it; both must be safe to call more than once.

## Spend the frame carefully

- Instance or merge repeated geometry. Share materials and geometries.
- Avoid allocating objects, reading layout, or setting React state every frame. Mutate refs and scene objects.
- Limit real-time shadows, transmission, large blurs, and full-screen passes. Bake or fake what does not change.
- Reduce pixels before removing the idea. Then simplify post-processing, shadows, particles, and geometry.
- Select quality from observed frame time as well as input type. Avoid rapid switching between tiers.
- Dispose of GPU geometries, materials, textures, render targets, and environment maps that you own. Removing an object from the scene does not free them. Do not dispose of assets still held in a shared loader cache.
- Precompile important materials to avoid a stall during the first scroll.

## Test failure deliberately

| Condition | Expected result |
| --- | --- |
| WebGL blocked or context lost | Matching still, usable copy and actions |
| Model or decoder fails | Still remains, no endless spinner |
| Slow connection | Offer appears first; 3D enhances later or is skipped |
| Reduced motion | Key story available without scroll animation |
| Navigation during loading | Work aborts, with no late reveal or leaked renderer |
| Repeated visits to the scene | Stable context count and GPU memory |

Set `alt` text on meaningful stills. Mark decorative canvases hidden from assistive technology, and give interactive ones an accessible name and controls. Hide the still from assistive technology when the canvas offers an equivalent.

Measure production builds with browser profiling and renderer statistics. Include a mid-range phone when available, since emulation does not reproduce its GPU, memory, or heat. Report what was measured and on which device.
