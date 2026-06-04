# 🛒 GreatCart - Frontend Client

Welcome to the **GreatCart** client application! This is the frontend interface for the GreatCart e-commerce platform, designed to provide a fast, responsive, and seamless shopping experience. 

## ✨ Key Features

- **Modern & Responsive UI**: Built with a mobile-first approach using **Tailwind CSS**.
- **Lightning Fast**: Powered by **Vite** and **React 19** for blazing-fast performance and HMR (Hot Module Replacement).
- **Seamless Navigation**: Client-side routing handled by **React Router v7**.
- **State & Data Fetching**: Efficient API requests and data handling using **Axios**.
- **User Feedback**: Elegant and interactive toast notifications via **React Hot Toast**.
- **Secure Integration**: Designed to seamlessly connect with the GreatCart Node.js backend for authentication, product management, and Stripe payments.

## 🛠️ Tech Stack

- **Framework**: [React](https://react.dev/) (v19)
- **Build Tool**: [Vite](https://vitejs.dev/)
- **Styling**: [Tailwind CSS](https://tailwindcss.com/) (v4)
- **Routing**: [React Router DOM](https://reactrouter.com/)
- **HTTP Client**: [Axios](https://axios-http.com/)
- **Notifications**: [React Hot Toast](https://react-hot-toast.com/)

## 🚀 Getting Started

Follow these steps to set up the client locally.

### Prerequisites

- Node.js (v18 or higher recommended)
- npm or yarn

### Installation

1. Open your terminal and navigate to the `client` directory (if you aren't already there):
   ```bash
   cd client
   ```

2. Install the required dependencies:
   ```bash
   npm install
   ```

### Running the App

Start the development server:

```bash
npm run dev
```

The application will be accessible at `http://localhost:5173`. 

### Building for Production

To create an optimized production build:

```bash
npm run build
```

This will generate the minified assets inside the `dist/` directory, ready for deployment.

## 🔗 Backend Connection

This client is part of a full-stack application and requires the **GreatCart Server** to be running for full functionality (user auth, cart management, Stripe checkout, etc.). 

Ensure your backend is running and that any required environment variables (e.g., your API base URL) are correctly configured in a `.env` file within the `client` directory if needed.

## 🤝 Scripts

- `npm run dev` - Starts the Vite development server.
- `npm run build` - Builds the app for production.
- `npm run preview` - Locally previews the production build.
- `npm run lint` - Runs ESLint to catch syntax and style issues.

---
*Built with ❤️ for GreatCart.*
