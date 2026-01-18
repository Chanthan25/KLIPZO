# KLIPZO

# EC | Fashion (2026) — Web + Mobile

Project: EC | Fashion  
Stack (Web): React (Vite), ES6+, CSS3 (Grid/Flexbox), React hooks  
Stack (Mobile): React Native (Expo recommended), React hooks, react-navigation

Overview
- Modern, responsive e-commerce web app built with React functional components and hooks.
- React Native mobile app with core screens.
- State management via hooks, Context API, and useReducer for cart.
- Smooth CSS animations and micro-interactions.
- LocalStorage persistence for cart.
- QR Code integration to deep link / open app or App Store page.

What you get
- Complete file structure with commented code
- Reusable components (Button, Card, Modal, Loader)
- Product catalog with filters & search
- Product details with gallery, size/color selection, review mock
- Shopping cart (add/remove/update qty) and price calculation
- Mock auth (login/register) with validation and real-time feedback
- Multi-step checkout mockup
- User profile (order history, wishlist)
- Mobile-first responsive CSS, with tablet & desktop optimizations
- React Native mobile app with core features and QR code component usage

How to run (Web)
1. Node 18+ recommended.
2. cd web
3. npm install
4. npm run dev
5. App runs at http://localhost:5173 (Vite default)

How to run (Mobile - Expo recommended)
1. Ensure `expo-cli` installed: `npm install -g expo-cli`
2. cd mobile
3. npm install
4. expo start
5. Scan the QR code in Expo devtools to run on phone or emulator.

QR Code
- Web includes generating a QR that encodes a deep link `ecfashion://open` and fallback App Store / Play Store URL.
- Mobile app listens to deep links via Expo Linking or react-navigation deep linking (see mobile/App.js).

License: MIT
