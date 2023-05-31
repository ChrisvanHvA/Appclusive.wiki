## Introduction

<br>

This document describes the coding conventions and standards used in this project.

<br>

## General

<br>

### Comments

- Try to section your code logically with dividers. You can use [Comment Divider](https://marketplace.visualstudio.com/items?itemName=stackbreak.comment-divider) extension for VSCode to make this easier. When using this extension, set you divider length to 40 in settings for consistency.
- Use comments to explain your code where necessary. Try to keep your code as self-explanatory as possible, but don't be afraid to use comments where necessary.
- When making sectioning comments, use capital letters and add a hashtag to the start for easy navigation. For example: `#SECTION NAME`.



### Formatting

- Use prettier to format your code. You can install [this](https://marketplace.visualstudio.com/items?itemName=esbenp.prettier-vscode) extension for VSCode to make this easier. CSS is excluded from formatting with Prettier.

<br>

## HTML

<br>

### Semantics

- Use HTML5 semantic elements where possible. Check [this](https://developer.mozilla.org/en-US/docs/Web/HTML/Element) for a list of semantic elements.
- Use `<div>` and `<span>` elements where no other semantic element is appropriate.
- Try to keep image file sizes as small as possible. Think about using SVGs and WebP where possible.
  - Tip: You can convert image easily to webp using [xnConvert](https://www.xnview.com/en/xnconvert/).

<br>

## CSS

<br>

### General

- Use either REM, percent or container query units for sizing. Avoid using pixels. Install [this](https://marketplace.visualstudio.com/items?itemName=cipchk.cssrem) extension to easily convert px to rem.
- Pixels can be used in borders, shadows and other similar properties.
- Use CSS variables where possible. You can also make variables for often reused values like box-shadows.

### Naming conventions
- [Naming convention for classes? BEM or something else?]

### Formatting

- Use 4 spaces for indentation.
- [Maijla can write her essay about formatting here]
- Try using shorthand properties where possible. For example, use `margin: 0;` instead of `margin-top: 0; margin-right: 0; margin-bottom: 0; margin-left: 0;`.

<br>

## Javascript

<br>

### General

- Use ES6 syntax where possible.
- Use `const` and `let` instead of `var`.
- Use arrow functions where possible.
- [more?]

<br>

## Other