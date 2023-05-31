## Introduction :clipboard:

In any software development project, maintaining consistent coding standards is vital for promoting readability, maintainability, and collaboration among developers. This wiki page serves as a comprehensive guide to outline the coding standards and best practices we follow within our team.

## Code comments 💬

Creating a well-organized and documented codebase can greatly enhance the readability and maintainability of our project. Here are some guidelines to follow when structuring the code and incorporating comments for clarity:

- Section your code logically: Divide your code into sections to improve readability and make it easier for others to navigate through your code. To achieve this, you can utilize dividers. You can use [Comment Divider](https://marketplace.visualstudio.com/items?itemName=stackbreak.comment-divider) extension for VSCode to make this easier. When using this extension, set you divider length to 40 in settings for consistency.
- Utilize comments for explanation: Use comments to explain your code where necessary. Try to keep your code as self-explanatory as possible, but don't be afraid to use comments where necessary.
- Employ sectioning comments: To further enhance the organization of the codebase, mostly CSS, consider using sectioning comments. These comments should be marked with capital letters and include a hashtag at the beginning to facilitate easy navigation. For example: `#SECTION NAME`.

## Code Formatting 📐
- Use prettier to format your code. You can install [this](https://marketplace.visualstudio.com/items?itemName=esbenp.prettier-vscode) extension for VSCode to make this easier. CSS is excluded from formatting with Prettier.

## General HTML standards 📙

When developing HTML code, we strive to incorporate best practices and utilizing appropriate elements. Here are our guidelines to follow:

- Utilize HTML5 semantic elements: Use HTML5 semantic elements where possible. Check [this](https://developer.mozilla.org/en-US/docs/Web/HTML/Element) for a list of semantic elements.
- Use `<div>` and `<span>` elements when appropriate: While semantic elements are preferable, there may be cases where no specific semantic element suits your needs. In such situations, you can resort to using the generic `<div>` and `<span>` elements. 
- Optimize image file sizes: Try to keep image file sizes as small as possible. Think about using SVGs and WebP where possible. Tip: You can convert image easily to webp using [xnConvert](https://www.xnview.com/en/xnconvert/).

## General CSS standards :blue_book:

Since we have **a lot** of CSS, it extremely important for the CSS to be organized and stay consistent. We have defined the following 'rules':

- Use either REM, percent or container query units for sizing. Avoid using pixels. Install [this](https://marketplace.visualstudio.com/items?itemName=cipchk.cssrem) extension to easily convert px to rem.
- Pixels can be used in borders, shadows and other similar properties.
- Use CSS variables where possible. You can also make variables for often reused values like box-shadows.
- Try using shorthand properties where possible. For example, use `margin: 0;` instead of `margin-top: 0; margin-right: 0; margin-bottom: 0; margin-left: 0;`.

When creating classes, we aim to stick to the [The BEM Naming Convention](http://getbem.com/naming/). Next, we should always nest the CSS according to the HTML structure with the `tab` key (4 spaces) and group attributes that are sort of related to each other, for example:

```css
.cards { ... }

    .card__item {
        display: flex;
        flex-direction: row;
        align-items: center;

        width: 100%;
        height: 200px;

        font-size: 2rem;
        text-align: center;
        color: red;

        background-color: green;
    }
```

## General Javascript standards 📕

For JS we use ES6 and kind of follow the same coding standards as [MDN](https://developer.mozilla.org/en-US/docs/MDN/Guidelines/Code_guidelines/JavaScript). So, when coding we always try to make sure our code is readable and easy to maintain by using expanded syntax. This means we write every line of JS on a new line, for example:

```javascript
const example = () => {
    console.log(`Hello world!`);
}
```

and **not**:

```javascript
const example = () => { console.log(`Hello world`); }
```
As seen in the examples above, ES6 uses backticks rather than regular quotations.

However, here are a few other specific rulesets we keep in mind when we am coding:
- No spaces after opening brackets — `(element)` and not `( element )`
- End all statements with a semicolon — `;`
- Space between control statement keyword, function, or loop keyword and its opening bracket — `if () { ... }` or `for () { ... }`
- Put comments on seperate lines preceding the code they are referring to
- When declaring variables, use `const` and `let`
- When declaring vairables, use clear variable names
