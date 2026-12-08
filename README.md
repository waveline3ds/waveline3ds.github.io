<p align="center"><img src="hero.png" alt="Waveline" width="720"></p>

<h3 align="center">Waveline sign-in page</h3>
<p align="center"><a href="https://waveline3ds.github.io/"><b>waveline3ds.github.io</b></a></p>

This is the page Waveline uses to sign you in to Spotify **from any browser** (phone, tablet or computer on the same Wi-Fi as the 3DS): no PC app needed, and no password typed on the 3DS.

1. On your 3DS, open **Waveline** and choose **Sign in**.
2. Type the address the 3DS shows (like `192.168.1.23`) into a browser on your phone, tablet or computer. It must be on the same Wi-Fi as the 3DS.
3. Log in on Spotify's own website.
4. Tap **Send to my 3DS**. Done.

### Privacy
- The page is static HTML, CSS and JavaScript. It has no server, no analytics, no cookies, and makes no requests of its own.
- It never sees your password, and never sees a Spotify access or refresh token.
- The code it shows is a one-time Spotify authorization code. It expires within minutes and only works together with a secret that never leaves your 3DS.
- It remembers your Client ID in your browser (Client IDs are public), so you only paste it once.
- You can remove access at any time at [spotify.com/account/apps](https://www.spotify.com/account/apps/).

### Setting up your Spotify app
In the [Spotify Developer Dashboard](https://developer.spotify.com/dashboard), add this exact Redirect URI to your app:

```
https://waveline3ds.github.io/
```

<sub>Waveline is not affiliated with Spotify or Nintendo.</sub>
