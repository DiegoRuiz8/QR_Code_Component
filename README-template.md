# Frontend Mentor - QR code component solution

This is my solution to the [QR code component challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/qr-code-component-iux_sIO_H). 

## Table of contents

- [Overview](#overview)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [Continued development](#continued-development)
- [Author](#author)

## Overview

### Screenshot

![](./screenshot.jpg)

### Links

- Solution URL: 
- Live Site URL: 

## My process

### Built with

- Semantic HTML5 markup
- Custom CSS properties
- Flexbox
- Mobile-first workflow
- Google Fonts (Outfit)

### What I learned

During this project I reinforced important CSS concepts:

```css
/* Perfect centering with flexbox */
.main {
    display: flex;
    justify-content: center;
    align-items: center;
    height: 100vh;
}

/* Importance of CSS reset */
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

/* Using CSS custom properties for colors */
:root {
    --light-gray: hsl(212, 45%, 89%);
    --grayish-blue: hsl(220, 15%, 55%);
    --dark-blue: hsl(218, 44%, 22%);
}

/* Responsive images */
img {
    max-width: 100%;
    height: auto;
    display: block;
}