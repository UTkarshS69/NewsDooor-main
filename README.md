# NewsDooor
 
![Animated flow from a search, through NewsAPI, to news cards](banner.svg)
 
**NewsDooor** is a browser-based news app built with **HTML, CSS, JavaScript and Bootstrap 5.3.2**. It fetches articles from **NewsAPI** and shows them as cards. The repository also contains **StromSnap**, a small weather page.
 
## Features
 
| NewsDooor (`Myt.html`) | StromSnap (`SS.html`) |
|---|---|
| Starts with news for `crime` | Starts with weather for `Boston` |
| Search any topic | Search any city |
| Previous and Next page buttons | Temperature, feels like, min and max |
| Cards with image, title, description and link | Humidity, clouds, wind, sunrise and sunset |
| Cookie consent message and terms page | |
 
## Data sources
 
| App | Service | Endpoint |
|---|---|---|
| NewsDooor | NewsAPI | `https://newsapi.org/v2/everything` |
| StromSnap | API Ninjas weather, through RapidAPI | `https://weather-by-api-ninjas.p.rapidapi.com/v1/weather` |
 
## How NewsDooor works
 
```mermaid
sequenceDiagram
  actor U as User
  participant P as Myt.html + Myt.js
  participant N as NewsAPI
  U->>P: open page or search
  P->>N: fetchNews(page, query)
  N-->>P: totalResults and articles
  P-->>U: result count and news cards
  U->>P: Previous / Next
  P->>N: fetchNews(new page, same query)
```
 
## How StromSnap works
 
```mermaid
flowchart LR
  A[Enter a city] --> B["getWeather(city)"] --> C[RapidAPI] --> D[Weather table]
```
 
## Project files
 
| File | Purpose |
|---|---|
| `Myt.html`, `Myt.css`, `Myt.js` | NewsDooor |
| `SS.html`, `SS.css`, `SS.js` | StromSnap |
| `cookies.html` | Cookie terms |
| `index.html` | "404 Page Not Found" page that links to `Myt.html` |
| `JSon.json` | Sample NewsAPI response |
| `1.jpg`, `2.jpg`, `123.jpg`, `1234.mp4` | Images and video |
 
## How to run
 
1. Clone the repository.
2. Get your own keys from NewsAPI and RapidAPI, and put them in `Myt.js` and `SS.js`. Never commit them.
3. Serve the folder with a local web server, such as the VS Code Live Server extension.
4. Open `Myt.html` for news or `SS.html` for weather.
