## ANTz WebGL version is UNDER DEVELOPMENT!!!!

ANTz WebGL is a 'LITE' viewer version of the ANTz app for web browser based display and selection of ANTz datasets.

- Works in a browser on mobile (Android, iOS) and desktop (Linux, OSX & Windows).
- Runs using Javascript.
- Load ANTz datasets from a MySQL server.
- Navigate and pick (node) objects.
- Open a 3rd party webpage associated with the selected node.

*Requires an HTML5 compatible browser with WebGL support (most of them).

In general, the 3D drawing of WebGL is based on OpenGL ES 2.0 which has similar performance (to ANTz app) for drawing large static scenes, but reduced interactive functionality.  This is due to the faster nature of C vs Javascript.  This limits interactive functionality and realtime data flow. For example, kinematic (animation) capabilities are inherently limited to a couple hundred nodes versus hundreds of thousands and also effects real-time data processing (a few thousand parameters a second versus millions).  However, we feel the need for delivering data through a browser is essential (required) for many use cases and users can always switch over to the ANTz desktop app and load the same data!

Key Differences between ANTz app and WebGL versions:
- WebGL runs on both desktops and mobile devices (any browser supporting HTML5).
- App runs only on desktop Windows, OSX (and occasionally linux).
- WebGL runs using Javascript, where as the desktop 'app' is written in C.
- C is 2-3 orders of magnitude faster (100X-1000X) faster than Javascript.
- WebGL has (very) limited functionality.
- App is the fully featured version of ANTz!
