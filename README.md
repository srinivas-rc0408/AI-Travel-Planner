AI Trip Planner 🌍✈️🌴
A modern, full-stack web application that leverages Artificial Intelligence to instantly generate highly personalized travel itineraries. Built with a responsive, dynamic UI, this application allows users to input their travel preferences—such as destination, duration, budget, and travel companions—and outputs a complete, day-by-day travel plan.

Features ✨
AI-Powered Itineraries: Generates day-by-day travel plans using the Google Gemini AI.
Smart Destination Autocomplete: Uses the Google Places API to accurately fetch and autocomplete global travel destinations.
Dynamic Image Integration: Automatically fetches real-world photos for hotels and attractions via the Google Places API.
Live Interactive Map: Plots your entire itinerary on a live interactive map using Leaflet, complete with custom markers and routed paths.
Secure Authentication: Integrates Google OAuth for fast and secure user logins.
Cloud Storage: Automatically saves all generated trips to your personal dashboard using Firebase Firestore.
Technology Stack 💻
Frontend: React, Vite, Tailwind CSS, Shadcn UI
Backend/Database: Firebase Firestore
Authentication: Google OAuth (@react-oauth/google)
APIs: Google Gemini AI, Google Places API (New)
Mapping: React Leaflet
Local Development Setup 🛠️
Clone the repository:

git clone https://github.com/Satyaprakash1235/Ai-trip-Plannner.git
cd Ai-trip-Plannner
Install dependencies:

npm install
Set up Environment Variables: Create a .env file in the root directory and add your API keys:

VITE_GOOGLE_PLACES_API_KEY=your_google_places_api_key_with_billing_enabled
VITE_GOOGLE_GEMINI_AI_API_KEY=your_gemini_api_key
VITE_GOOGLE_AUTH_CLIENT_ID=your_google_auth_client_id
Run the development server:

npm run dev
The application will be accessible at http://localhost:5173.

Deployment 🚀
This project is optimized for deployment on Vercel or Firebase Hosting. Simply link this GitHub repository to your preferred hosting provider, configure the environment variables, and deploy!
