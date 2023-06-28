This week my main focus was creating (frontend) some of the pages. I started of with the dashboard page. The desktop version was already coded, but the mobile version wasn't there yet. Since I designed the dashboard page last week, it would be a good fit for me to actually code the page. 

**Dashboard:**

<img width="291" alt="Screenshot 2023-06-28 at 13 01 06" src="https://github.com/ChrisvanHvA/Appclusive/assets/89778503/e577290b-7be8-4492-87e6-d7e1882551cf">

The curves (that connect the search bar with the header), I created with a background and `::before` and `::after` elements.

```css
#searchbar {
    background: linear-gradient(to bottom, var(--primary-color) 70%, transparent 30%);
}
#searchbar::before,
#searchbar::after {
    content: '';
    position: absolute;
    bottom: 0;
    width: 1.85rem;
    height: 2rem;
    background-color: var(--primary-bg);
    z-index: -1;
}
#searchbar::before {
    left: 0;
    border-radius: 0 100% 0 0; 
}
#searchbar::after {
    right: 0;
    border-radius: 100% 0 0 0; 
}
```

**Settings:**

![settings](https://github.com/ChrisvanHvA/Appclusive/assets/89778503/b0a88b28-e185-4519-bdfc-a1d4be3235d7)

---

## Code review

At the end of the week I had a code review with Robert. I didn't necessarily had any questions, but thought it was a good idea to hear Roberts opinion on the project so far. Robert was pleased with our progress so far. He did provide feedback on our map structure, suggesting that it might be excessively divided considering the project's scope. While it is common and beneficial in larger projects, it may not be necessary for this particular project. Since we had already implemented this, we agreed to maintain it as is.

---

## Reflection

This week, my primary focus was on frontend development for some of the pages. Besides that I did a lot of small improvements, not really interesting to show tho. The code review later on in the week showed that we are on the right track! Next week we'll start the week of by doing a user test at [EEND](https://eend.nl/) in Utrecht, which I'm looking forward to.
