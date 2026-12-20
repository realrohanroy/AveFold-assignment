# Starry Night Profile Card

A responsive personal profile page for Rohan Roy, built with OpenAI Codex for the AveFold Software Engineer practical assignment. The page is a single HTML file with embedded CSS, JavaScript, artwork, and star data.

## Run locally

1. Clone the repository or download `index.html`.
2. Open `index.html` in a modern desktop or mobile browser.

The page runs offline and requires no package installation, build step, or server.

## Features

- **Profile** with a role, three technical skills, and links to LinkedIn and GitHub.
- **Light and dark modes** with a saved preference, a cloudy daytime background, and a star field in dark mode.
- **Copy email** via the envelope button, with confirmation or a selectable address when clipboard access is unavailable.
- **Interactive sky view** that docks the card at the top. Drag to explore a wide-angle view of the cataloged sky. Hover over a constellation to reveal its outline, tap to reveal it briefly on touchscreens, or use **Find an object** to point the view at a named star or constellation.
- **Motion effects** include a pointer-responsive card border and occasional shooting stars. The opening sweep and meteors respect the system’s reduced-motion setting.

## Implementation

The page uses semantic HTML and CSS for the card and its responsive layout. Vanilla JavaScript handles the theme preference, clipboard, and sky controls. Canvas renders stars by apparent magnitude and projects their cataloged positions through a virtual camera. The sky is an offline visualization of celestial coordinates with simulated meteors.

## Verification

Tested in Microsoft Edge using viewport widths from 320 to 1440 pixels. Checks covered theme persistence, clipboard success and fallback, mouse and touch interaction with constellations, card docking, and meteor visibility around the card on mobile.

## Credits

Star positions, magnitudes, names, and constellation line data are adapted from [D3-Celestial](https://github.com/ofrohn/d3-celestial). Its attribution and license are included in `index.html`.
