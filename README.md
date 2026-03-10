# Premium Full-Screen YouTube Video Player

A high-performance, responsive YouTube video player contained in a single HTML file. Designed for cinematic full-screen loops with aggressive autoplay capabilities.

## Features

- **Single-File Architecture**: Everything (HTML, CSS, JavaScript) is bundled into `index.html`.
- **Responsive Full-Screen**: Automatically adjusts to any screen size (desktop, tablet, mobile) to ensure 100% viewport coverage.
- **Aggressive Autoplay**: Uses a "silent-start" bypass strategy. If the browser blocks sound on load, the video starts muted immediately and unmutes on the first user click.
- **Infinite Looping**: Zero-lag manual loop triggers via the YouTube IFrame API.
- **No Native Controls**: Completely hides YouTube branding, progress bars, and interaction menus for a clean look.
- **Custom Minimalist UI**: Includes a "Glassmorphism" styled Stop/Play button.

## How to Run

1. Open `index.html` in any modern web browser (Chrome, Firefox, Edge, Safari).
2. The video will start playing automatically.
3. If the video is muted due to browser policy, simply click anywhere on the page to enable sound.

## Technical Notes

- **Autoplay Policy**: Modern browsers require user interaction for unmuted sound. This project attempts unmuted playback first, then falls back to muted playback to ensure the video always runs.
- **YouTube API**: Uses the official YouTube IFrame Player API for high performance and reliable playback tracking.
- **Video Selection**: The player is currently configured to loop the following YouTube video: `https://www.youtube.com/watch?v=hDr_M06Fkyg`
