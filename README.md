# House Painting

A simple web app to create a house using **HTML** and **CSS**. This project demonstrates the use of CSS positioning, absolute and relative elements, and basic styling to build a functional house layout with a roof, chimney, windows, and door.

## Features

- Fully functional house structure with `div` elements for:
  - Chimney
  - Roof
  - Two windows
  - Door
- Uses **relative positioning** for the house container and **absolute positioning** for all children.
- Triangle roof created using CSS borders.
- Proper placement of windows and door inside the house boundaries.
- Chimney placed behind the roof using `z-index`.
- Fully passes all lab tests for a **Build a House Painting** project.


## Project Structure
house-painting/
├── index.html
├── styles.css
└── README.md

## User Stories Covered

1. Create a `div` with an id of `house`.
2. Set `position: relative` for `#house`.
3. Set `width: 500px` and `height: 400px` for the house.
4. Add a `background-color` and `border` to the house.
5. Add five children elements: `#chimney`, `#roof`, `#window-1`, `#window-2`, `#door`.
6. All immediate children have `position: absolute`.
7. Set `width`, `height`, `border`, and `background-color` for all children.
8. Place `#roof` at the top of the house.
9. Place `#door` at the bottom of the house.
10. Position windows below the roof and above 1/3 of door height.
11. Set horizontal placement for windows and door inside house borders.
12. Place `#chimney` at the top with a `z-index` behind the house.

## How to View

1. Clone the repository:
   ```bash
   git clone <your-repo-url>
2. Open index.html in your browser.

License
This project is open source and free to use.