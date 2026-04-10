### Vite Reconnection Errors (localhost:3000)
If you see console errors like `[vite] connect to ws://localhost:3000/`, it means you are running the frontend in **development mode**. The Vite HMR client will poll port 3000 indefinitely for code updates. 

**Solution:** For standalone or production use, ensure you run `npm run build` in the `frontend` directory and serve the resulting `dist` folder using Nginx or another web server. Do not use `npm run dev` for the "PWA" experience.

### WebSocket Connection Failed
Ensure your backend instance is reachable. If you are using self-signed certificates, you must visit the backend URL (e.g., `https://localhost:8443/q/health`) once in your browser and click "Proceed" to accept the certificate before the WebSocket can connect.


More to be added...