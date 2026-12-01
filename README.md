# Frontend Mentor - Tip calculator app solution

This is a solution to the [Tip calculator app challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/tip-calculator-app-ugJNGbJUX). Frontend Mentor challenges help you improve your coding skills by building realistic projects.

## Table of contents

- [Frontend Mentor - Tip calculator app solution](#frontend-mentor---tip-calculator-app-solution)
	- [Table of contents](#table-of-contents)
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
This challenge had quite a bit going on. In addition to responsive layouts, form validation, and active-state styling—things we’ve seen in other challenges—we needed to embellish the form fields and create a custom tip radio button with an attached number input.

That last part was perhaps the most unique challenge I’ve faced yet. I set up the tip percentage buttons as radio controls so that only one could be selected at a time. For the custom amount, however, I needed to attach a number input to the last radio control, so I created a div to hold both. I then used JavaScript to update values, checked states, and required states whenever either input was used.

Another hurdle was keeping the code DRY and relying on pure functions wherever possible. Because the DOM needed to update in response to form entries, not every function could be pure. After some research and help from Google AI Mode, I found a way to separate my JavaScript into calculation, state management, and DOM manipulation responsibilities.

The concept was somewhat familiar thanks to my experience with React and Redux, but thinking through where each function belonged was still a challenge. Much of the code was retyped from the AI-generated result, though I made some minor corrections and sought clarification to ensure I understood each step and the overall flow.


### The challenge

Users should be able to:

- View the optimal layout for the app depending on their device's screen size
- See hover states for all interactive elements on the page
- Calculate the correct tip and total cost of the bill per person

### Screenshot

- Desktop View ![screenshot](./images/screenshots/screenshot-desktop.png)
- Desktop View with a number input active. The Bill, Custom tip amount and People fields all have the same active state styles. ![screenshot](./images/screenshots/screenshot-desktop-active-number.png)
- Desktop View with a preset tip percentage button selected (15%). ![screenshot](./images/screenshots/screenshot-desktop-active-tip.png)
- Desktop View with Bill and Number of People input errors ![screenshot](./images/screenshots/screenshot-desktop-invalid.png)
- Desktop View with calculations completed ![screenshot](./images/screenshots/screenshot-desktop-success.png)
- Desktop View with reset button focused or hovered ![screenshot](./images/screenshots/screenshot-desktop-success-active.png)
- Tablet View  
  ![screenshot](./images/screenshots/screenshot-tablet.png)
- Tablet View with a number input active.  
  ![screenshot](./images/screenshots/screenshot-tablet-active.png)
- Tablet View with Bill and Number of People input errors.  
  ![screenshot](./images/screenshots/screenshot-tablet-invalid.png)
- Tablet View with calculations completed.  
  ![screenshot](./images/screenshots/screenshot-tablet-success.png)
- Mobile View  
  ![screenshot](./images/screenshots/screenshot-mobile.png)
- Mobile View with a number input active  
  ![screenshot](./images/screenshots/screenshot-mobile-active.png)
- Mobile View with Bill and Number of People input errors  
  ![screenshot](./images/screenshots/screenshot-mobile-invalid.png)
- Mobile View with calculation completed  
  ![screenshot](./images/screenshots/screenshot-mobile-success.png)

### Links

- Solution URL: [https://github.com/kkanit22/FEM-3-4-tip-calculator-app](https://github.com/kkanit22/FEM-3-4-tip-calculator-app)
- Live Site URL: [https://kkanit22.github.io/FEM-3-4-tip-calculator-app/](https://kkanit22.github.io/FEM-3-4-tip-calculator-app/)

## My process

### Built with

- Semantic HTML5 markup
- CSS custom properties
- Flexbox
- JavaScript
- Mobile-first workflow
- DOM Manipulation

### What I learned

The main thing I learned from this challenge is that while pure functions may not be practical for much of front-end JavaScript, there are other ways to make code easier to follow, maintain, and reuse. In this case, only my validation and calculation functions were pure. However, I was able to organize the rest of my code into separate areas: state management, DOM manipulation, and event handling.

This separation makes it easier to focus on specific aspects of the application when maintaining or updating the code. While it might be overkill for a project of this size, it is a common pattern in front-end development and a good one to practice early.

### Continued development

In future projects I intend to keep a close eye on my code structure and clarity. In particular a separation of DOM manipulations from the rest of the code seems a minimum for keeping the JavaScript clean.

### Useful resources

- [Google Search AI Overview](https://www.google.com) - While this is a general and vague resource, it is the one which helped me refactor my JavaScript.

### AI Collaboration

I did not use any agentic AI, but I submitted my original code through Google Search with a prompt asking how to make the JavaScript pure. The AI Overview suggested the separation-of-concerns and state management approach that I used. I found it reminiscent of older React sites built with Redux, and I think it provides a good model to build upon.

## Author

- Frontend Mentor - [@kkanit22](https://www.frontendmentor.io/profile/kkanit22)