# Annive

A romantic, responsive anniversary website for Precious Jhulies and Juhn Michael, built with Python and Streamlit. It includes a welcome screen, live anniversary timers, an optional photo gallery and MP3 player, a typewriter love letter, and an interactive surprise.

## Project structure

```text
Annive/
├── app.py
├── requirements.txt
├── README.md
└── assets/
    ├── photos/
    │   └── .gitkeep
    └── music/
        └── .gitkeep
```

The app's upload controls accept photos and music at runtime; no personal photos or songs need to be committed to GitHub. Uploaded files are validated and embedded into the page for the current Streamlit session. They are not written to disk or retained as a permanent gallery. Use MP3 audio for the widest browser support. Playback is user-initiated.

## Run locally

Python 3.10 or later is recommended.

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
streamlit run app.py
```

Open the local URL printed by Streamlit, usually <http://localhost:8501>. On Windows, activate the virtual environment with `.venv\Scripts\activate` instead.

## Run in GitHub Codespaces

1. Push this project to a GitHub repository, then open it and choose **Code → Codespaces → Create codespace on main** (or open an existing Codespace).
2. In the Codespaces terminal, install the app:

   ```bash
   python -m pip install -r requirements.txt
   ```

3. Start Streamlit on the Codespaces network interface:

   ```bash
   streamlit run app.py --server.address 0.0.0.0
   ```

4. When Codespaces detects port `8501`, choose **Open in Browser** in the Ports tab. Set the port visibility to **Private** unless you intentionally want to share the site.

## Add your photos and song

Open **Personalize the celebration** above the website, then upload up to 10 JPEG, PNG, or WebP photos (5 MB each and 20 MB combined) and optionally one MP3 (up to 15 MB). Add captions below the uploader. The first valid photo is also used in the hero. Uploads are session-only: a server restart, session expiration, or redeploy clears them. The default gallery remains polished when no media is uploaded.

## Publish with GitHub and Streamlit Community Cloud

1. Create a GitHub repository and push the project:

   ```bash
   git add app.py requirements.txt README.md assets
   git commit -m "Build anniversary website"
   git branch -M main
   git remote add origin https://github.com/YOUR-USERNAME/YOUR-REPOSITORY.git
   git push -u origin main
   ```

   Replace the repository URL with your own. If a remote is already configured, skip `git remote add`.

2. Sign in at [share.streamlit.io](https://share.streamlit.io/) with GitHub and authorize access to the repository.
3. Select **Create app**, choose the repository and `main` branch, and set the main file path to `app.py`.
4. Select **Deploy**. Community Cloud installs the dependency from `requirements.txt`; the app does not rely on a local development URL or local media files.
5. To publish changes later, commit and push them to the selected branch. Community Cloud will redeploy the app.

Streamlit Community Cloud has its own resource and upload limits. The app applies smaller per-file limits and keeps uploads in memory; do not treat it as permanent media storage. The Google Fonts link is optional—system serif and sans-serif fonts provide a fallback if fonts cannot be fetched.
