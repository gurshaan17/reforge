# Typography and composition

Lean type gives the object room and the offer authority. Aim for few styles, strong scale contrast, and precise spacing.

## Choose a small system

Start with one excellent variable sans, or a sans and one expressive face used sparingly. Two weights are often enough. Choose from the brand's character and actual glyphs, and check language coverage, figures, punctuation, and licence.

| Character | Direction | Open families to evaluate |
| --- | --- | --- |
| Precise, contemporary | Neutral grotesque, slightly tight | Geist, Instrument Sans, Hanken Grotesk |
| Confident, sculptural | Wide or variable-width sans at a medium weight | Mona Sans, Archivo, Anybody |
| Editorial, luxurious | Light, high-contrast serif with a quiet sans | Newsreader, Fraunces, Instrument Serif |
| Technical, crafted | Sans with a limited mono for real data | IBM Plex, Commit Mono, Martian Mono |

These are candidates, not defaults. Compare the real headline in two or three before choosing. Do not reach for uppercase mono labels just to look technical.

## Set the roles

Adapt this starting scale to the typeface:

```css
:root {
  --display: clamp(2.75rem, 1.4rem + 5vw, 7.25rem);
  --title: clamp(1.45rem, 1.2rem + 0.85vw, 2.25rem);
  --lead: clamp(1.2rem, 1.1rem + 0.5vw, 1.65rem);
  --body: clamp(1.0625rem, 1rem + 0.2vw, 1.2rem);
  --small: clamp(0.9375rem, 0.91rem + 0.1vw, 1.0625rem);
}
```

- **Display:** line height around 0.92–1.05 and tracking around -0.02 to -0.05em. Tighten less for serifs, light weights, and small screens. Check collisions between descenders and ascenders.
- **Body:** line height around 1.45–1.6, 45–70 characters, near-zero tracking.
- **Labels:** sentence case by default, readable size, and only when they add information. Avoid a small label above every heading.
- **Numbers:** tabular figures for changing prices and specifications.
- **Weight:** medium at a large size often feels more refined than extra bold. Ultra-light text needs size and strong contrast.

Use `text-wrap: balance` for short headings and `pretty` for prose. Test the longest real copy, 200% zoom, and fallback fonts. Subset and preload only the critical font files, and match fallback metrics when practical.

## Compose type with the object

Treat the object as a typographic element with mass:

- Let it interrupt, sit between, or pass in front of a decorative wordmark. Keep the actual headline unobscured and semantic.
- Align text to a consistent grid even when the object breaks it.
- Reserve calm areas for reading. If text needs heavy shadows or a blurred box to survive, change the framing or background.
- Use a dramatic difference between display and supporting text, with little in between.
- Vary density between sections: monumental, intimate, practical. Avoid repeating a centred heading and three cards.
- Use lines, boxes, rounded corners, and shadows only when they clarify structure or belong to the art direction.

Premium space has intent. Each gap should group, separate, or focus; an empty screen with weak copy is only empty.

## Recompose for phones

Do not shrink the desktop hero. Decide what the thumb, headline, action, and object each need in portrait. The object may move lower, crop deliberately, or become a shorter scene, but the offer and action stay on the first screen. Use `svh` for stable full-height sections, respect safe areas, and check short landscape screens. Make primary touch targets at least about 44 CSS px.

## Move type with restraint

Reserve line or word reveals for one or two important headings. Keep text present in the document, split only after fonts load, restore the original markup afterward, and preserve the accessible name. Body copy, prices, and form instructions should appear immediately.
