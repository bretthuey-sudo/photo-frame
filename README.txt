PHOTO FRAME — FIRST VERSION

What it does
- Select photos from the iPad or Mac (photos are kept locally in the browser).
- Full-screen slideshow with crossfade or Ken Burns motion.
- Adjustable interval and sequential/random order.
- Clock and date overlay.
- Local weather and daily high/low (location permission + internet required).
- Multiple built-in countdown timers with a sound when they finish.
- Attempts to keep the screen awake while the page is open.

QUICK TEST ON YOUR MAC
1. Unzip the package.
2. Open Terminal and change to the folder containing index.html:
   cd /path/to/ipad_photo_frame
3. Start a local web server:
   python3 -m http.server 8000
4. On your Mac, open http://localhost:8000

OPEN IT ON YOUR IPAD
1. Make sure the iPad and Mac are on the same Wi-Fi network.
2. Find your Mac's local IP address in System Settings > Wi-Fi > Details.
3. On the iPad, open Safari and visit http://MAC-IP-ADDRESS:8000
   (replace MAC-IP-ADDRESS with the address shown on your Mac).
4. Select photos and allow location access for weather.

IMPORTANT
- This is a first working prototype, not yet an installed/offline Home Screen app.
- iPad Safari may restrict location access and screen-wake features on a plain local-network HTTP address. If weather/location or Home Screen installation is blocked, the next step is to host the app over HTTPS (for example, GitHub Pages).
- The slideshow runs while Safari keeps the page active. iPadOS may suspend browser pages when you leave Safari or lock the iPad.
- Photos selected through the browser are not uploaded by this app. Reloading the page clears the current photo selection; persistent photo-library access is not available to a simple web page.
- Timers run only while the page remains active; iPadOS may suspend them if Safari is backgrounded.
\n\nPHOTO DISPLAY UPDATE\nPhotos now use Fit to Screen (object-fit: contain), so the entire image remains visible without cropping. Any unused screen area is filled with a softly blurred, darkened version of the same photo.\n