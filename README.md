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

![Desktop (1440px) screenshot of the Suite landing page](./screenshot.jpg)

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

**5. Make small icons easier to tap**

The social icons stay 20px as designed, while an `::after` with `inset: -12px` extends each click area to 44 × 44px.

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
