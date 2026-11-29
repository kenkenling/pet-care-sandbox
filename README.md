# Pet- care Snadbox

A browser pet-care sandbox with a three-month responsibility challenge. Choose from 32 pet types, enter a starting budget, select your time zone on the world clock map, and care for a household that can grow through species-specific reproduction. Food and care items can be clicked or dragged into the world; placed items can be moved and reused. Pets move around a low-poly 3D habitat.

## Play

The public game is published from [`dist/index.html`](dist/index.html) with GitHub Pages. The standalone trail game is [`dist/parkour.html`](dist/parkour.html).

The default clock follows midnight in the selected time zone and catches up after browser reloads. You can instead accelerate a simulated day to 60, 15, or 3 seconds, or pause and advance manually. Needs continue to change while the simulation clock is running. When health reaches zero, a pet dies and the final grade is reduced. A passing score is 70%; care can continue after the 90-day report.

The game saves in the browser's local storage, so each browser has its own save. `dist/first-model.html` is an earlier prototype.

Melon Sandbox is a 2D physics sandbox. This project uses an original pet-care simulation and 3D animals; it does not use the reference game's source code. Care guides link to animal-welfare and veterinary resources. This simulation is a learning aid, not a substitute for real veterinary care or checking local rules.
