# Responsive Product Pricing Cards

A responsive SaaS pricing section with a Monthly/Yearly billing toggle, Popular and Best Value ribbons, and smooth hover effects. Built with HTML, CSS and vanilla JavaScript.

**Live demo:** https://vinaypurud.github.io/Responsive-Product-Pricing-Cards/

## About the project

This is Project 03 of my Fullstack Web Development internship with InternCircle. The page shows three plans (Starter, Pro and Team) for a fictional product called Fieldnote. All prices are made up.

## Features

- **Billing toggle:** switches every price and its "per month" / "per year" label at once. Yearly billing is 20% cheaper than 12 monthly payments.
- **Data in HTML:** each price has `data-monthly` and `data-yearly` attributes, so the script has no repeated numbers.
- **Badge ribbons:** the Pro plan is marked Popular and the Team plan is marked Best Value.
- **Highlighted plan:** the Popular card is larger, with a coloured border and a dark fill.
- **Hover effects:** cards lift with a CSS transition and `translateY(-6px)`, with a stronger shadow.
- **Reduced motion:** transitions and movement are turned off for users with `prefers-reduced-motion`.
- **Responsive layout:** CSS Grid with three columns on desktop. Below 800px the cards stack into one column with the Popular plan first.
- **Accessibility:** the toggle uses real `<button>` elements with `aria-pressed`, and keyboard focus is visible.
- **Background design:** soft gradient glows, a faint dot grid and a mint band behind the cards.

## Plans

| Plan | Monthly | Yearly |
| --- | --- | --- |
| Starter | ₹199 | ₹1,910 |
| Pro (Popular) | ₹499 | ₹4,790 |
| Team (Best Value) | ₹999 | ₹9,590 |

## Tech stack

- HTML5
- CSS3 (Grid, transitions, transforms, media queries)
- JavaScript (ES6)

## Project structure

```
Responsive-Product-Pricing-Cards/
├── index.html
├── style.css
├── script.js
└── README.md
```

## Run locally

1. Clone the repository:
   ```bash
   git clone https://github.com/vinaypurud/Responsive-Product-Pricing-Cards.git
   ```
2. Open the folder in VS Code.
3. Right-click `index.html` and choose **Open with Live Server**, or open the file directly in your browser.

## What I learned

- Building card components with CSS
- Using transitions and transforms
- Switching content with a small JavaScript toggle
- Designing a clear call to action

## Author

**Vinay Purud**
BCA student and full-stack developer, Solapur, India
