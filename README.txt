C38 Redux Announcements

Standalone C38 Redux announcement package. This package is not merged with the older Frilleds or generic announcement package.

Files:
- announcement.html: desktop/web control panel and feed
- ios.html: dedicated iPhone/iPad layout, using the same backend and account system
- server.js: backend
- package.json: Node dependencies and start command
- C38ReduxAnnouncements.cs: Unity client script
- C38Redux_Abstract_GreenBlack.svg: abstract green/black background asset

Deploy the backend to a Node host such as Render. Use npm install as the build command and npm start as the start command. Configure the backend's required environment variables. Set the backend URL in the web/iOS pages and in the Unity component as applicable.

The backend prototype currently keeps its data in memory; data may reset when the server restarts or redeploys.
