# Frontend Mentor - Social links profile solution

This is a solution to the [Social links profile challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/social-links-profile-UG32l9m6dQ). Frontend Mentor challenges help you improve your coding skills by building realistic projects. 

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

![](./assets/images/social-links-profile-screenshot.png)


### Links

- Solution URL: [Solution URL](https://www.frontendmentor.io/profile/DA-IsaacUdofia)
- Live Site URL: [Live site URL](https://da-isaacudofia.github.io/social-links-profile-main/social-links-profile-main/)

## My process

### Built with

- Semantic HTML5 markup
- CSS custom properties
- Flexbox
- CSS Grid
- Mobile-first workflow

### What I learned

Working through this project reinforced how to load and configure a local variable font using @font-face instead of relying on external font CDNs, as well as how to structure semantic navigation lists (<ul> -> <li> -> <a>) styled as full-width interactive buttons with matching :hover and :focus-visible states:

```css
@font-face {
  font-family: "Inter";
  src: url("../assets/fonts/Inter-VariableFont_slnt,wght.ttf") format("truetype");
  font-weight: 100 900;
  font-style: normal;
  font-display: swap;
}

.social-links a {
  display: block;
  width: 100%;
  padding: 12px;
  border-radius: 8px;
  background-color: var(--Grey-700);
  transition: background-color 0.2s ease, color 0.2s ease;
}

.social-links a:hover,
.social-links a:focus-visible {
  background-color: var(--Green);
  color: var(--Grey-900);
}

```

### Continued development

In future projects, I want to continue practicing:
• Combining local @font-face rules with fluid responsive typography
• Building accessible keyboard focus indicators (:focus-visible) on every interactive control
• Maintaining clean, single-project repositories with descriptive commit histories

### Useful resources

- [MDN Web Docs - @font-face](https://developer.mozilla.org/en-US/docs/Web/CSS/@font-face) - Clear reference for loading local variable fonts and setting weight ranges (100 900).
- [MDN Web Docs - : focus-visible](https://developer.mozilla.org/en-US/docs/Web/CSS/:focus-visible) - Helped ensure keyboard users get the same visual highlight as mouse hover states.


### AI Collaboration

I used an AI assistant to set up local @font-face rules, and refine responsive padding and interactive hover/focus transitions.
- Gemini
- Asked for help with the mobile responsiveness and 
- Everything turned out perfect


## Author

- Github - [@DA-IsaacUdofia](https://github.com/DA-IsaacUdofia)
- Frontend Mentor - [@DA-IsaacUdofia](https://www.frontendmentor.io/profile/DA-IsaacUdofia)
- Twitter - [@DA_IsaacUdofia](https://x.com/DA_IsaacUdofia)

