# GitHub Username Search

A small web app that looks up GitHub user profiles and displays avatar, username, join date, repo/follower stats and basic profile info.

## Tech stack
- HTML — app structure and UI.
- Tailwind CSS — utility-first styling (project uses Tailwind classes).
  - Quick dev option: add CDN in the HTML head:
    ```html
    <script src="https://cdn.tailwindcss.com"></script>
    ```
  - For production, use the local Tailwind build (tailwindcss + postcss).
- JavaScript — fetches data from the API and updates the DOM.

## API
This app uses the GitHub Users API:
https://api.github.com/users/{username}

Replace `{username}` with the GitHub username to fetch profile data. Note: unauthenticated requests are rate-limited. To avoid limits, add a personal access token and send it in an Authorization header from your client or server.

Example fetch (place in script.js):
```js
fetch(`https://api.github.com/users/${username}`, {
  // headers: { Authorization: 'token YOUR_PERSONAL_ACCESS_TOKEN' } // optional
});
```

## Images / Demo
The repository includes three screenshots that illustrate the app UI and behavior:
- /Images/screenshot-1.png  
  ![screenshot-1](./Images/1.png)
- /Images/screenshot-2.png  
  ![screenshot-2](./Images/2.png)
- /Images/screenshot-3.png  
  ![screenshot-3](./Images/3.png)

If your image filenames differ, update the paths above.

## How to run (Windows)
1. Open `index.html` in a browser, or serve the folder:
   - Quick: run in project folder:
     ```
     python -m http.server 8000
     ```
     Then open http://localhost:8000
   - Or use a static server (npm) / Live Server extension in VS Code.
2. Enter a GitHub username in the search box and submit.

## Files of interest
- `index.html` — layout and Tailwind classes.  
- `script.js` — API calls and DOM updates.  
- `assets/Images/` — screenshots used in this README and app.

## Notes
- Check GitHub API docs for rate limits and response fields.
- For production, avoid embedding tokens in client-side code; proxy requests via a server if you must use a token.

