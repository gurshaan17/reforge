---
name: reforge-3d
description: Design and build premium interactive 3D websites that sell, with a signature WebGL or Three.js moment, lean typography, scroll choreography, tactile components, and a clear buying path. Use for 3D product launches, client websites, agency or portfolio sites, configurators, and scroll-driven brand sites, or to add an interactive 3D hero. For conventional landing-page redesigns or onboarding without 3D, use reforge instead.
---

# Reforge 3D

Build a site people want to touch, show to someone, and buy from. The visitor should remember one thing they did, understand what is being sold, and know how to get it.

Two standards apply equally:

- **Craft:** one original idea, executed with convincing material, light, type, and response.
- **Commerce:** the offer, evidence, and next step stay clear and usable, including when the 3D never loads.

When they conflict, protect the buying path and find a better expression of the idea. Never solve the conflict by making the site generic.

## Set the brief

Inspect the project, brand assets, product material, and any existing site. Establish:

- **Offer:** what is sold, to whom, at what price or commitment.
- **Action:** the single primary conversion, such as buy, book, or request a quote.
- **Doubt:** the main reason a suitable buyer would hesitate.
- **Assets:** the real models, photography, footage, fonts, and proof available.
- **Limits:** stack, deadline, devices, and anything that must not change.

When the site is for a studio's or freelancer's customer, read [Client projects](references/client-projects.md) before choosing the concept. It covers intake, scope, previews, feedback, and handover.

Ask only for missing facts that would materially change the result; otherwise state an assumption and proceed. Never invent prices, clients, testimonials, results, awards, or scarcity. Leave a clearly marked gap and list it at handoff.

Preserve an existing brand unless a rebrand is authorized. With a new brand, choose a specific direction and commit to it. Use the project's existing stack. A critique request gets a critique; a build request gets a working site.

## Work in this order

The order matters: starting with the canvas tends to produce a demo with a website attached.

### 1. Find the signature moment

Read [Concept](references/concept.md). Write one sentence before building:

> The visitor **[does something]** to **[an object or space]**, and it shows them **[a reason to buy]**.

"Pull the cookie apart to see the molten centre" passes. "Particles float behind the headline" does not. Consider several ideas privately, reject the ones a competitor could reuse unchanged, and build the strongest. Present alternatives only if asked.

### 2. Design the sale

Read [Selling](references/selling.md). Map the page as questions a buyer asks, then assign each part of the experience to one of them. Write real copy now; it determines the composition.

### 3. Build the complete static page

Read [Typography and composition](references/typography.md). Build all sections, real text, navigation, forms, and a high-quality still in place of the 3D. It must already look premium and be able to convert. This version becomes the first paint, the fallback, and the reduced-motion base, so it is not throwaway work.

### 4. Make the object convincing

Read [Scene](references/scene.md). Choose the asset route honestly, then get silhouette, material, light, and framing right in a still frame before animating. If it looks unconvincing while still, motion will not rescue it.

### 5. Add response and choreography

Read [Interactive components](references/components.md) for direct manipulation and interface controls, and [Choreography](references/choreography.md) for scroll, camera, and transitions. Make the signature moment excellent before adding a second one.

### 6. Harden it

Read [Performance and resilience](references/performance.md). Load it when setting up the renderer too, because loading, disposal, and render-loop decisions are expensive to retrofit.

For a small request, such as adding a 3D hero to a finished page, keep the order but scale down each step and leave the rest of the site alone.

## Non-negotiables

1. The offer and primary action are visible on the first screen without waiting for 3D, sound, a preloader, or an "enter" gate.
2. Headlines, copy, prices, links, and forms are real HTML. Text drawn in a canvas has an HTML equivalent.
3. Purchase and contact paths never depend on WebGL, dragging, hovering, or finishing a scroll sequence.
4. Every manipulation works by pointer, touch, and keyboard, and vertical swipes still scroll the page.
5. Reduced motion removes automatic, parallax, and scroll-driven movement. It keeps direct control where practical, such as turning a product, without inertia.
6. The canvas renders only when something changes and it is on screen.
7. A failed model, lost context, or slow phone leaves a composed page, not a hole.
8. Assets, fonts, and models are licensed for the project; record required credits.

## Avoid the generic 3D look

These signal a template when used without a reason: a glossy blob or torus knot, floating primitives, a particle field as the main idea, purple-blue glow on black, glass cards everywhere, bloom hiding weak modelling, a custom cursor on every page, text revealing on every section, a marquee of invented logos, and labels such as "Scroll to explore" standing in for a real invitation.

Any technique can be right when the product calls for it. Apply this test: swap in a competitor's logo. If the page still makes sense, the concept is not specific enough.

## Verify

Run the site and inspect it; code review cannot establish visual quality. Capture the first paint, the settled hero, several points through each scroll sequence, and every section at desktop and phone sizes. Look at the images, name specific faults, fix them, and capture again.

**Craft**

- Is the signature moment understood and discovered without instructions beyond a short cue?
- Does any single frame hold up as a poster? Check edges, contact shadows, highlights, crops, and text overlaps.
- Do lower sections, forms, menus, and the footer receive the same care as the hero?

**Commerce**

- From the first screen alone, can someone say what this is, who it is for, and what to do next?
- Does the interaction answer a buying question, and is there a relevant next step where interest peaks?
- Complete the primary conversion path by keyboard and on a phone-sized viewport. Do not submit real orders or messages without authorization.

**Resilience**

- Test with WebGL unavailable, the model request failing, reduced motion on, and a throttled connection.
- Scroll quickly, reverse, resize mid-sequence, jump to an anchor, reload halfway down, and leave and return.
- Check the console, idle rendering, repeated mounting, and the project's own type, lint, and build checks.

An emulated phone checks layout, not GPU speed. Report real-device performance as unverified unless it was measured on one. Stop when the listed faults are fixed rather than adding effects.

## Deliver

Summarize the concept in a sentence, how it supports the sale, what was built, and what was checked. List missing facts, placeholder content, asset credits, and untested devices. Do not claim conversion improvements without measurement; suggest the one comparison most worth testing. Do not publish or deploy unless asked.
