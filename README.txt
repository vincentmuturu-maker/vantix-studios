VANTIX STUDIOS PWA FILES

Upload these files into the ROOT of your GitHub repository:
- index.html (replace the existing lowercase index.html)
- manifest.webmanifest
- sw.js
- icons/ (upload all three PNG files inside this folder)

Keep the folder structure exactly as shown:
repository root/
  index.html
  manifest.webmanifest
  sw.js
  icons/
    icon-192.png
    icon-512.png
    icon-512-maskable.png

After committing the files, wait for GitHub Pages to deploy.
Then open https://vincentmuturu-maker.github.io/vantix-studios/ in Chrome on Android.
Use Chrome menu (three dots) > Install app or Add to Home screen.

Note: The install option appears when the browser recognizes the PWA requirements.
The service worker provides offline caching for the main page and app icons after the
first successful visit. External links (Amazon, Big Cartel, Jumia, social sites) still
need an internet connection.
