# Notes

Instructions:

- ✅ Create a project and a repository called `media-queries-practice`
- ✅ Inside your project folder, create a folder called css in the root level with a file named `style.css` inside it.
- ✅ Create your `index.html` and `notes.md` at the root level of your project.
- ✅ Copy and paste the following code into their appropriate files.

## Video Notes

VIDEO: CSS Media Queries & Responsive Web Design tutorial for Beginners

- https://youtu.be/69IbzTWg5PM - 27 mins
- Most often you look at the browser viewport width
- The following element is necessary to allow for responsive designs:
  - `<meta name="viewport" content="width=device-width, initial-scale=1.0">`
- CSS media query syntax:

```css
@media media-type and (condition: breakpoint) {
  /* CSS rules */
}
```

- There are many different conditions you can use
- `min-width` -> mobile-first: "starting from...and continuing..."
- `max-width` -> "up to...and stopping"
- Other condition examples:
  - `orientation: landscape`
  - `min-aspect-ratio: 16/9`
- `radial-gradient()`: starts from the center

## Common Media Query breakpoints:

| Breakpoint         | Description             |
| ------------------ | ----------------------- |
| < 481px            | Mobile devices          |
| 481px — 768px      | iPads, Tablets          |
| 769px — 1024px     | Small screens, laptops  |
| 1025px — 1200px    | Desktops, large screens |
| 1201px and greater | Extra large screens, TV |

## Bootstrap breakpoints:

| Breakpoint | Description |
| ---------- | ----------- |
| < 576px    | xs          |
| >= 576px   | small       |
| >= 768px   | medium      |
| >= 992px   | large       |
| >= 1200px  | xl          |
| >= 1400px  | 2xl         |

## Tailwind breakpoints:

| Breakpoint | Description |
| ---------- | ----------- |
| < 640px    | xs          |
| >= 640px   | small       |
| >= 768px   | medium      |
| >= 1024px  | large       |
| >= 1280px  | xl          |
| >= 1536px  | 2xl         |

## Breakpoints from my research

| Breakpoint | In above tables?             |
| ---------: | :--------------------------- |
|   <= 359px | **Ignore** below 360:        |
|            | _only Opera Mini or_         |
|            | _devices like smart watches_ |
|     >= 360 | No                           |
|     >= 375 | No                           |
|     >= 414 | No                           |
|     >= 601 | No                           |
|     >= 768 | All 3                        |
|     >= 800 | No                           |
|     >= 816 | No                           |
|     >= 992 | Bootstrap, Tailwind          |
|    >= 1100 | No                           |
|    >= 1280 | Bootstrap, Tailwind          |
|    >= 1366 | No                           |
|    >= 1440 | No                           |
|    >= 1536 | Tailwind                     |
|    >= 1600 | No                           |
|    >= 1920 | No                           |
