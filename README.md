<p align="center"><img src="hero.png" alt="Waveline" width="720"></p>

<h3 align="center">Waveline sign-in page</h3>
<p align="center"><a href="https://waveline3ds.github.io/"><b>waveline3ds.github.io</b></a></p>

This is the page Waveline uses to sign you in to Spotify **with your phone**: no PC needed, and no password typed on the 3DS.

1. On your 3DS, open **Waveline** and choose **Sign in with phone**.
2. Scan the code on the 3DS screen with your phone's camera.
3. Log in on Spotify's own website.
4. Point the 3DS camera at the code your phone shows. Done.

### Privacy
- The page is static HTML, CSS and JavaScript. It has no server, no analytics, no cookies, and makes no requests of its own.
- It never sees your password, and never sees a Spotify access or refresh token.
- The code it shows is a one-time Spotify authorization code. It expires within minutes and only works together with a secret that never leaves your 3DS.
- It remembers your Client ID on your phone (Client IDs are public), so you only paste it once.
- You can remove access at any time at [spotify.com/account/apps](https://www.spotify.com/account/apps/).

### Setting up your Spotify app
In the [Spotify Developer Dashboard](https://developer.spotify.com/dashboard), add this exact Redirect URI to your app:

```
https://waveline3ds.github.io/
```

<sub>QR codes are drawn with Project Nayuki's QR Code generator library (MIT). Waveline is not affiliated with Spotify or Nintendo.</sub>
