# GPX Py – Folder Structure
GPX Py – Folder Structure

### Media Storage Structure
```
media/
└── <Artist>/
    └── <Album>/
        ├── artwork/
        │   └── cover.jpg       # Extracted from ID3
        ├── tracks/
        │   └── song-title.mp3  # MP3 uploaded by user
        └── gpx/
            └── song-title.gpx  # Tab file uploaded separately
```

### Django Project Structure
```
gpxpy/
├── gpxpy/             # Main Django project settings and URLs
├── tabs/              # Main app for music/tab handling
├── templates/         # HTML templates for rendering views
└── static/            # CSS, JS, image assets
```


