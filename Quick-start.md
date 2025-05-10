### Installing plugin
1. Download plugin's [binaries](https://github.com/maliavko/spotifar/releases/)
2. Unpack the archive into your %FARHOME%\Plugins\ folder
3. If everything was right, you'll see a dedicated plugin's menu in the "Plugin Commands" dialogs in Far Manager (F11)
### Obtaining Spotify API tokens
1. Open a [Spotify developers dashboard](https://developer.spotify.com/dashboard)
2. Click "Create App" button, input your information
   - "App name" and "App description" are up to you
   - "Redirect URIs" - http://127.0.0.1:5000/auth/callback
   - "Which API/SDKs are you planning to use?" - pick "Web API" and "Web Playback SDK"
   - Consent an agreement with Spotify's terms and save your data
### Plugin configuration
1. Open up plugin's configuration dialog in Far Manager (Shift+Alt+F9) and select corresponded Spotifar option
2. In the dialog menu proceed with "General" option
3. In the "Spotify API" settings block input your freshly obtained "Client ID" and "Client Secret"
4. Leave "Port" data unchanged, or put the one you like, not forgetting to edit accordingly your callback url, used in the Spotify dashboard