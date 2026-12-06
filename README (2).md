# Frontend Mentor - Blog preview card solution

This is a solution to the [Blog preview card challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/blog-preview-card-ckPaj01IcS). Frontend Mentor challenges help you improve your coding skills by building realistic projects.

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

- See hover and focus states for all interactive elements on the page

### Screenshot

![Screenshot of the blog preview card on a yellow background](./screenshot.png)

### Links

- Solution URL: [Add solution URL here](https://your-solution-url.com)
- Live Site URL: [Add live site URL here](https://your-live-site-url.com)

## My process

### Built with

- Semantic HTML5 markup (`main`, `article`, `time`, `footer`)
- CSS custom properties for colours, shadows and font sizes
- Flexbox for centering the card and laying out its content
- Fluid typography with `clamp()`
- Self-hosted Figtree font with `@font-face`

### What I learned

The brief asked for smaller font sizes on mobile **without using media queries**. I did this with `clamp()`, which sets a minimum size, a size that grows with the screen width, and a maximum size:

```css
--fs-title: clamp(1.25rem, 1.15rem + 0.45vw, 1.5rem); /* 20px on mobile -> 24px on desktop */
```

I also learned to style keyboard focus as well as mouse hover, so people who navigate with the Tab key can see where they are:

```css
.card__title a:hover,
.card__title a:focus-visible {
  color: var(--yellow);
}
```

Storing the colours from the style guide as CSS custom properties (`--yellow`, `--gray-950`, etc.) meant I only had to write each colour once.

### Continued development

I want to keep practising responsive layouts and accessibility, especially checking colour contrast and testing pages with only a keyboard.

### Useful resources

- [MDN: clamp()](https://developer.mozilla.org/en-US/docs/Web/CSS/clamp) - Explains how `clamp()` works for fluid sizing.
- [CSS-Tricks: A Complete Guide to Flexbox](https://css-tricks.com/snippets/css/a-guide-to-flexbox/) - A visual reference for Flexbox properties.
- [MDN: :focus-visible](https://developer.mozilla.org/en-US/docs/Web/CSS/:focus-visible) - How to show focus styles for keyboard users.

### AI Collaboration

I used Claude, an AI assistant, to help build this project and to explain the code. I asked it to explain the parts I didn't understand, such as how `clamp()` works and why focus styles matter for keyboard users.


## Author

- Frontend Mentor - [@yourusername](https://www.frontendmentor.io/profile/yourusername)
- GitHub - [@yourusername](https://github.com/yourusername)
- Name - Akinola Pelumi Precious
