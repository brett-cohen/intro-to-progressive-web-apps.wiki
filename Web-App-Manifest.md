A web app manifest is simply a JSON file that determines how your app appears and behaves to users.

## Key Properties
* name/short_name - Used on the home screen and install prompt
* icons - Used in the browser tab, splash screen, app icon, wherever the OS shows an icon for the app, etc
* start_url - Used to direct the user to the starting page
* display - How the app is shown to the user, such as standalone native app or fullscreen

Chrome will automatically generate a splash screen for your app using the name, background_color, and icons properties. 


### Example Manifest from Create React App
```json
{
  "short_name": "React App",
  "name": "Create React App Sample",
  "icons": [
    {
      "src": "favicon.ico",
      "sizes": "64x64 32x32 24x24 16x16",
      "type": "image/x-icon"
    },
    {
      "src": "logo192.png",
      "type": "image/png",
      "sizes": "192x192"
    },
    {
      "src": "logo512.png",
      "type": "image/png",
      "sizes": "512x512"
    }	    
  ],
  "start_url": ".",
  "display": "standalone",
  "theme_color": "#000000",
  "background_color": "#ffffff"
}

