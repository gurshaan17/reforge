# Choreography

Scroll should reveal information in an order that builds desire. The visitor remains in control.

## Write the sequence

Plan three to five beats before coding. For each, define the message, the object's state, the camera, and the readable content.

> Arrive: whole product and offer → Approach: material becomes tactile → Open: hidden construction → Resolve: chosen version beside its price and action

Include holds, where scroll changes little and the visitor can read. Make the last frame of one section become the first useful composition of the next: an object docks into the gallery, a cut face becomes a background, a selected item becomes the order summary.

## Protect scrolling

- Keep native direction and allow immediate reversal.
- Use one major pinned sequence by default, and keep it as short as the story permits. Every short scroll should produce a visible, meaningful change.
- Place reading, comparison, pricing, and forms in normal flow.
- Never trap wheel or touch input, force section snapping, or wait for an animation before allowing movement.
- On phones, shorten or replace pinned sequences. Resize handling must tolerate the browser bar changing height.
- Keep anchors, browser history, keyboard scrolling, find-in-page, and restored scroll positions working.

Usability studies by [Nielsen Norman Group](https://www.nngroup.com/articles/scrolljacking-101/) found that scroll manipulation often disorients people, especially when long or combined with reading. Treat it as a cost the story must justify.

## Use one clock

Smooth scrolling is optional. Skip it if native scrolling already feels right. If using Lenis with GSAP, drive both from the same ticker so HTML and WebGL do not drift:

```js
import gsap from 'gsap'
import { ScrollTrigger } from 'gsap/ScrollTrigger'
import Lenis from 'lenis'

export function startScroll({ trigger, onProgress }) {
  gsap.registerPlugin(ScrollTrigger)
  const media = gsap.matchMedia()

  media.add('(prefers-reduced-motion: no-preference)', () => {
    const lenis = new Lenis({ anchors: true, lerp: 0.12 })
    const tick = seconds => lenis.raf(seconds * 1000)
    lenis.on('scroll', ScrollTrigger.update)
    gsap.ticker.add(tick, false, true) // before scene updates

    const sequence = ScrollTrigger.create({
      trigger,
      start: 'top top',
      end: 'bottom bottom',
      onUpdate: self => onProgress(self.progress),
      onRefresh: self => onProgress(self.progress),
    })

    return () => {
      sequence.kill()
      gsap.ticker.remove(tick)
      lenis.destroy()
      onProgress(0)
    }
  })

  return () => media.revert()
}
```

Use a tall trigger with a `position: sticky` stage inside it. Collapse the trigger's extra height under reduced motion, or a long blank area will remain. Import Lenis's stylesheet, or provide equivalent rules, and exclude scrollable dialogs with its prevention option or attribute.

Treat scroll progress as input: the callback stores a target and requests a frame. Compute each pose directly from progress so that jumping to 70% gives the same frame as scrolling there. Avoid chains of enter and leave callbacks that depend on history.

## Combine movements cleanly

Let each source own a separate value, then combine them once per frame:

- scroll owns the story pose;
- pointer or drag adds a limited offset;
- entrance animation adds a temporary offset;
- viewport layout owns framing.

Fade pointer influence out as the story takes over. Ease camera position, target, and field of view together; animating them independently causes seasickness. Use frame-rate-independent damping:

```js
value += (target - value) * (1 - Math.exp(-speed * deltaSeconds))
```

## Time the interface

Use a consistent character, then vary duration by distance and importance. Starting points: 120–200 ms for press and hover, 180–300 ms for menus and selections, 400–700 ms for spatial transitions, and up to about 1.2 s for a single, noninteractive entrance. Never delay an action to finish an entrance.

Animate each piece of content in once, if at all. Keep reveals short and let content be readable before JavaScript runs. Prefer `transform` and `opacity` for frequent DOM animation.

## Provide the still version

Under reduced motion, show the key beats as ordinary sections or stills with the same information. Remove smoothing, parallax, automatic rotation, large zooms, and scrubbed camera movement. User-started manipulation can remain when it moves directly with input and stops with it.
