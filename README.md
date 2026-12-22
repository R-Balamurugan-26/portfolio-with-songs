# Portfolio with songs (private)

The version of the portfolio where all five songs play in the player at the bottom right. Keep this repository private: four of the songs are commercial releases. The public site is https://r-balamurugan-26.github.io

Player order: 99 problems (Hugo), my song (Balamurugan R), ey inge paaru (Anirudh Ravichander), last 7 minutes (Sai Abhyankkar), the metro proposal (Sai Abhyankkar), then three tracks synthesised in the browser.

## Run it

1. Code > Download ZIP, unzip, and open the folder in Antigravity.
2. In the terminal: `python -m http.server 8080` (or `npx -y serve . -l 8080`)
3. Open http://localhost:8080

Do not double-click index.html; the music needs a local server.

## Add a song

Put the MP3 in this folder, then add a line to the `const T=[` list in index.html: `['song name, artist',0,'filename without .mp3'],`
