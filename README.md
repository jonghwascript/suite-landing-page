# Frontend Mentor - Suite landing page solution

This is a solution to the [Suite landing page challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/suite-landing-page-tj_eaU-Ra). Frontend Mentor challenges help you improve your coding skills by building realistic projects.

## Table of contents

- [Overview](#overview)
  - [The challenge](#the-challenge)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [Continued development](#continued-development)
  - [Useful resources](#useful-resources)
  - [AI Collaboration](#ai-collaboration)
- [Author](#author)

## Overview

### The challenge

Users should be able to:

- View the optimal layout depending on their device's screen size
- See hover states for interactive elements

### Screenshot

**Desktop (1440px)**

![Desktop (1440px) screenshot of the Suite landing page](./screenshot.jpg)

| Tablet (768px) | Mobile (375px) |
| :---: | :---: |
| <img src="./screenshot-tablet.jpg" alt="Tablet (768px) screenshot of the Suite landing page" width="460" /> | <img src="./screenshot-mobile.jpg" alt="Mobile (375px) screenshot of the Suite landing page" width="230" /> |

- **Tablet**: The stats move below the hero as a row of three, and the testimonial stacks with centered text.
- **Mobile**: Everything becomes a single column, and the hero switches to the landscape image.

### Links

- Solution URL: [GitHub repository](https://github.com/jonghwascript/suite-landing-page)
- Live Site URL: [GitHub Pages](https://jonghwascript.github.io/suite-landing-page/)

## My process

### Built with

- Semantic HTML5 markup (`dl` for the stats, `figure` / `blockquote` / `figcaption` for the testimonial)
- CSS custom properties as design tokens (colors, spacing, font sizes, radius, page width)
- Flexbox
- CSS Grid
- Mobile-first workflow with `em` breakpoints (`48em` tablet, `64em` desktop)
- `<picture>` with WebP and PNG sources in 1x and 2x
- BEM-style class names (`c-hero__title`, `c-testimonial__quote`, …)

### What I learned

**1. Size the heading in `em` to keep its line break**

The heading breaks into the same two lines in every design, but its size goes from 38px to 72px. A width in `em` grows with the font, so one value works at every breakpoint and no `<br>` is needed:

```css
.c-hero__title {
  width: 8.82em; /* 635px at the 72px desktop size */
}
```

On tablet and desktop the heading is wider than its grid column, which creates the overlap with the phone image.

**2. Slide the footer background behind the card**

The footer color starts halfway up the testimonial card. The footer moves up with a negative margin and adds the same amount back as padding, so its content stays in place. The overlap is measured from the bottom of the card, so it still works when the quote gets longer:

```css
.c-footer {
  margin-block-start: calc(var(--footer-overlap) * -1);
  padding-block: calc(var(--footer-overlap) + var(--footer-gap))
    var(--space-500);
}
```

**3. Share the leftover space with `fr`**

On desktop only the phone image has a fixed width. The columns beside it split the remaining space in the same ratio as the design, so the layout also fits at 1024px:

```css
.c-hero {
  grid-template-columns: minmax(0, 474fr) 21.875rem minmax(0, 286fr);
}
```

**4. Fade in a gradient on hover**

A `background` gradient can't transition from a solid color. The gradient sits on a `::before` layer instead, and only its `opacity` changes.

The layer needs `z-index: -1` to stay behind the text, but that alone sends it behind the button's own background too. `isolation: isolate` makes the button a stacking context, so the order becomes background → gradient → text:

```css
.btn--filled {
  position: relative;
  isolation: isolate;
}

.btn--filled::before {
  z-index: -1;
}
```

**5. Make small icons easier to tap**

The social icons stay 20px as designed, while an `::after` with `inset: -12px` extends each click area to 44 × 44px.

**6. `position: relative` is often enough without `z-index`**

A positioned element is painted above non-positioned ones, even with no `z-index`. The heading already had `position: relative` for its curved line, so it sat above the phone image by itself. I removed the extra `position` and `z-index` from its wrapper, and screenshots at four widths stayed identical.

**7. Turn a Figma position into a center point**

Figma's Y is the top edge of a shape. The glow is placed by its center with `translate(-50%, -50%)`, because the blurred SVG (518px) is much larger than the visible circle (246px) but both share the same center. So half the height is added to Y:

```css
.c-testimonial__picture::before {
  /* Y 3 + radius 123 = 126px = 7.875rem */
  top: calc(var(--photo-overflow) + 7.875rem);
  transform: translate(-50%, -50%);
}
```

**8. Read a focus ring from two shadows**

Figma draws the focus state as a 3px shadow in the background color on top of a 6px navy one. What you see is a 3px gap and a 3px ring (6 − 3). `outline` with `outline-offset` gives the same look, and its transparent gap works on any background:

```css
a:focus-visible {
  outline: 3px solid var(--color-neutral-900);
  outline-offset: 3px;
}
```

**9. Keep distance variables positive**

`--photo-overflow` pulls the photo up in one rule and pushes the glow down in another. Storing the plain height and flipping it with `calc(var(--photo-overflow) * -1)` where needed keeps both rules easy to read.

### Continued development

- **Color contrast**: White text over the orange end of the button's hover gradient has low contrast. I kept it to match the design.
- **Self-hosted fonts**: Epilogue loads from Google Fonts. Hosting it with the site would remove the extra connections.
- **Browser testing**: The layout has only been checked in Chrome so far. Firefox and Safari are next.

### Useful resources

- [MDN - Responsive images](https://developer.mozilla.org/en-US/docs/Web/HTML/Guides/Responsive_images) - How `<picture>`, `media` and `srcset` choose an image.
- [MDN - clamp()](https://developer.mozilla.org/en-US/docs/Web/CSS/clamp) - Used to shrink the headings on narrow phones.
- [MDN - overflow: clip](https://developer.mozilla.org/en-US/docs/Web/CSS/overflow) - Stops the blurred glow from causing a horizontal scrollbar.
- [MDN - :focus-visible](https://developer.mozilla.org/en-US/docs/Web/CSS/:focus-visible) - Showing focus outlines only for keyboard users.

### AI Collaboration

I built this project with **Claude Code** in VS Code, connected to the design through the Figma MCP server.

- **How I used it**: Claude Code read the Figma file, wrote the HTML and CSS, compared the result with the design, and drafted the commit messages and this README.
- **What worked well**: Comparing Chrome screenshots with the Figma frames. It exposed a misplaced curve and a starter pattern that didn't match the design. The final pixel difference was about 1.1% on desktop, 2.5% on tablet and 3.3% on mobile. Automated axe checks found no accessibility violations.
- **What didn't**: The first version wasn't right everywhere. The hero image grew too large just below the tablet breakpoint, which only showed up when testing widths between the design sizes.

## Author

- GitHub - [@jonghwascript](https://github.com/jonghwascript)
