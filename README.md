<div align="center">
<img width="1200" height="475" alt="GHBanner" src="https://github.com/user-attachments/assets/0aa67016-6eaf-458a-adb2-6e31a0763ed6" />
</div>

# Run and deploy your AI Studio app

This contains everything you need to run your app locally.

View your app in AI Studio: https://ai.studio/apps/drive/1Uts5QTQFUSfLmHdRtYNG3j8UrEYTlIYq

## Run Locally

**Prerequisites:**  Node.js

**Prerequisites:** Node.js

1. Install dependencies:
   `npm install`
2. Set the `GEMINI_API_KEY` in [.env.local](.env.local) to your Gemini API key
2. Set the `GEMINI_API_KEY` in `.env.local`
3. Run the app:
   `npm run dev`

## Deploy on Netlify

This project is now configured for Netlify using `netlify.toml`.

1. Push this repository to GitHub/GitLab/Bitbucket.
2. In Netlify, choose **Add new site → Import an existing project**.
3. Select your repository.
4. Netlify will automatically use:
   - Build command: `npm run build`
   - Publish directory: `dist`
5. Add required environment variables in Netlify Site Settings (if needed).
6. Deploy the site.
