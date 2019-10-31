A service worker is a JavaScript file running in its own thread that will act as a local installed web server or web proxy for a PWA, including resources and API calls. The service worker downloads resources (html, js, images, etc) locally and serves those resources to the web runtime (browser, PWA window). 

API calls go through the service worker to the server. If there is no connection, the service worker still has the content locally and can serve it to the web runtime.

Service workers are an exception to traditional single threaded JavaScript, but they do not require mutex.

![](https://github.com/Chloroplast/intro-to-progressive-web-apps/blob/master/PWA%20Diagram.png)

## Characteristics
* Runs client-side in browsers engine
* HTTPS required
* Installed by a web page
* Has its own thread and lifecycle
* Acts as a network proxy or local web server
* Can run in background
* Can have multiple service workers, but they must have different scopes

## Advantages
* Fast loading with local cache
* Offline support serving locally
* Query the context to offer the best experience
* Data synchronization with the server

## Lifecycle
![](https://github.com/Chloroplast/intro-to-progressive-web-apps/blob/master/Service%20Worker%20Lifecycle.png)