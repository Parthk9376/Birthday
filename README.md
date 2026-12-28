# Archita (Baala) — Birthday Website

A static, mobile-friendly birthday website. It uses plain HTML, CSS and JavaScript, so no build step is required.

## Add your personal media before deploying

Put your files in the `assets` folder:

- `photo1.jpg`
- `photo2.jpg`
- `photo3.jpg`
- `our-song.mp3`

The three image slots and music player already point to these exact paths. You can use `.png` or `.webp` too, but if you do, update the matching filenames in `index.html`.

**Important:** Do not upload private photos or music unless you are comfortable storing them in your GitHub repository. For a public repository, anyone can view/download those files. Use a private repository if you want to limit access to the source files.

## Deploy on Render

1. Create a new GitHub repository, for example `archita-birthday`.
2. Upload `index.html`, `render.yaml`, and the `assets` folder (with your photos/song).
3. On Render, choose **New + → Static Site** and connect your GitHub repository.
4. Render should detect `render.yaml`. If configuring manually:
   - Build command: leave blank
   - Publish directory: `.`
5. Click **Create Static Site**. Render will give you a public `onrender.com` URL.
6. After every change pushed to GitHub, Render can automatically redeploy.

## Notes

- The music starts only after Archita taps the music button; browsers generally block autoplay.
- Photos and music committed under `assets/` are visible to everyone who can access the website.
- The birthday date and messages are in `index.html`; edit the text directly to make them more personal.
