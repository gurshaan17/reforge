# Interactive components

Good interaction feels obvious, responds immediately, and gives something back. Choose one signature component and support it with quiet, familiar controls.

## Choose by purpose

| Component | Use it to | Essential behavior |
| --- | --- | --- |
| Turntable | Inspect form and finish | Bounded pitch, gentle inertia, reset, keyboard rotation |
| Exploded view | Explain construction | Parts follow real assembly; labels are selectable HTML |
| Configurator | Choose colour, material, or size | Real options, named selection, live price, state carried to checkout |
| Material inspector | Prove texture | Detail follows pointer or tap, with an ordinary close-up alternative |
| Break, pour, or assemble | Create desire | Immediate response, clear reversal, no repeated waiting |
| Before-and-after | Prove a change | Aligned subjects, slider input, labels on both states |
| Work gallery | Show capability | Real screenshots, clear titles, quick access to live work or details |
| Spatial menu | Express a world | Ordinary links in a familiar order, with no hunting required |

## Make manipulation physical

- Respond on pointer down. During a drag, stay attached to the hand; add inertia only after release.
- Give the object weight through damping and limits. Resist near a boundary instead of stopping abruptly.
- Provide a short cue near the object, such as "Drag to turn", plus a small one-time movement when motion is allowed. Remove the cue after first use.
- Make the first attempt succeed. Use generous hit areas and avoid precision games.
- Provide reset or reversal, and visible pressed, selected, loading, and focus states.
- Do not hide essential information behind hover. Sound is off until requested and always has a visible control.

A minimal turntable that keeps vertical page scrolling on touch and stops rendering at rest:

```js
export function createTurntable(element, { invalidate, reducedMotion = () => false }) {
  const events = new AbortController()
  const options = { signal: events.signal }
  let angle = 0
  let velocity = 0
  let pointer = null
  let lastX = 0
  let lastTime = 0

  element.style.touchAction = 'pan-y'

  element.addEventListener('pointerdown', event => {
    if (pointer !== null || event.button !== 0) return
    pointer = event.pointerId
    lastX = event.clientX
    lastTime = event.timeStamp
    velocity = 0
    element.setPointerCapture(pointer)
  }, options)

  element.addEventListener('pointermove', event => {
    if (event.pointerId !== pointer) return
    const change = ((event.clientX - lastX) / element.clientWidth) * Math.PI * 1.5
    const seconds = Math.max((event.timeStamp - lastTime) / 1000, 0.001)
    angle += change
    velocity = Math.max(-6, Math.min(6, change / seconds))
    lastX = event.clientX
    lastTime = event.timeStamp
    invalidate()
  }, options)

  const release = event => {
    if (event.pointerId !== pointer) return
    pointer = null
    if (reducedMotion() || event.timeStamp - lastTime > 80) velocity = 0
    invalidate()
  }
  element.addEventListener('pointerup', release, options)
  element.addEventListener('pointercancel', release, options)

  element.addEventListener('keydown', event => {
    const direction = { ArrowLeft: -1, ArrowRight: 1 }[event.key]
    if (!direction && event.key !== 'Home') return
    event.preventDefault()
    velocity = 0
    angle = direction ? angle + direction * 0.2 : 0
    invalidate()
  }, options)

  return {
    get angle() { return angle },
    step(deltaSeconds) {
      if (pointer !== null) return false
      angle += velocity * deltaSeconds
      velocity *= Math.exp(-4 * deltaSeconds)
      if (Math.abs(velocity) < 0.01) velocity = 0
      return velocity !== 0
    },
    dispose() { events.abort() },
  }
}
```

Make the interactive element focusable, name it, and describe its controls. A turntable with a meaningful bounded value can use slider semantics; otherwise pair it with labelled previous, next, and reset buttons. Do not announce every frame to assistive technology.

## Build configurators for decisions

Use native radio groups for exclusive choices and show each option's name, not only a colour. Keep the object's camera and light steady while options change so differences are easy to compare. Update price and availability from the real data source, and distinguish an unavailable option from a loading one. Preload a likely next texture, and retain the old material until the new one is ready.

Store the selection outside the canvas. The form, cart, URL when appropriate, and scene read the same state. The complete choice must be possible when WebGL fails.

## Finish the ordinary parts

Navigation, buttons, dialogs, accordions, and forms carry much of the premium feel. Prefer native elements, visible labels, stable dimensions, and precise states. Use one button system across the site. Reserve magnetic buttons, cursor effects, and tilt for a deliberate brand reason, and limit them to devices with a fine pointer.

Return focus when a dialog closes. Keep the page usable if a third-party video, font, or analytics script fails. Give project tiles and product cards one clear destination rather than several competing effects.
