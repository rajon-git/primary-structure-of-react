1. npm create vite@latest frontend -- --template react
2. cd frontend
3. npm install 

npm install react-router-dom
npm install @reduxjs/toolkit react-redux
npm install axios
npm install react-hot-toast
npm install -D tailwindcss @tailwindcss/vite

in vite.config.js => 
        import { defineConfig } from 'vite'
        import react from '@vitejs/plugin-react'
        import tailwindcss from '@tailwindcss/vite'

        export default defineConfig({
          plugins: [
            react(),
            tailwindcss(),
          ],
        })

in main.jsx =>
    import React from 'react'
    import ReactDOM from 'react-dom/client'
    import { BrowserRouter } from 'react-router-dom'
    import { Provider } from 'react-redux'

    import App from './App'
    import './index.css'

    import { store } from './app/store'

    ReactDOM.createRoot(document.getElementById('root')).render(
      <React.StrictMode>
        <Provider store={store}>
          <BrowserRouter>
            <App />
          </BrowserRouter>
        </Provider>
      </React.StrictMode>
    )

npm run dev
