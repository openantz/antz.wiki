## ANTz WebGL version is UNDER DEVELOPMENT!!!!

ANTz WebGL client is a 'LITE' version of the ANTz app, key features:
- Works in a browser on mobile (Android, iOS) and desktop (Linux, OSX & Windows).
- Load ANTz datasets from a MySQL server or using a (static scene) glTF file.
- Texture map support.
- Text Tags (toggle on/off)
- Object picking to auto-center (navigation methods).
- 'U' key functionality opens 3rd party webpages with record_id or custom URL.
- Hide / Unhide by branch-level.
- Runs using Javascript.

*Requires an HTML5 compatible browser with WebGL support (most of them).

In general, the 3D drawing of WebGL is based on OpenGL ES 2.0 which has similar performance (to ANTz app) for drawing large static scenes, but reduced interactive functionality.  This is mostly due to the faster nature of C vs Javascript which inherently limits interactive functionality and realtime data flow. For example, kinematic (animation) capabilities are reduced to a couple hundred nodes versus hundreds of thousands and performance also effects real-time data processing (thousands of parameters per second versus millions).  Other inherent limitations are imposed by the browsers security model and lack of 3rd party library functionality that is inherent to C (such as OSC support).  However, we feel the need for delivering data through a browser is essential (and required) for many use cases and users can always switch over to the ANTz desktop app and load the same data!

Key Differences between ANTz app and WebGL versions:
- WebGL runs on both desktops and mobile devices (any browser supporting HTML5).
- App runs only on desktop Windows, OSX (and occasionally linux).
- WebGL runs using Javascript, where as the desktop 'app' is written in C.
- C is 2-3 orders of magnitude faster (100-1000X) faster than Javascript.
- WebGL has (very) limited functionality (no support for 3rd party C libraries.)
- App is the fully featured version of ANTz!

Worth noting, that with substantial efforts (people with funds to optimize and build-out) the gap between the app and web versions can be narrowed to a factor of 10-100X, depending on the function.

Related issues:
- #223 - 3D Model Export
- #250 - WebGL browser using JavaScript with RESTful exchange
- #251 - JavaScript API using RESTful JSON exchange