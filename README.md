# Weather App

A modern React TypeScript weather application with real-time weather data and 5-day forecasts.

## Features

- 🔍 Search weather by city name
- 🌡️ Current weather conditions (temperature, humidity, wind speed, pressure)
- 📅 5-day weather forecast
- 📱 Responsive design with Tailwind CSS
- 🎨 Beautiful gradient UI with emoji weather indicators

## Getting Started

### Prerequisites

- Node.js (v16 or higher)
- npm or yarn

### Installation

1. Install dependencies:
```bash
npm install
```

2. Get an API Key:
   - Go to [OpenWeatherMap](https://openweathermap.org/api)
   - Sign up for a free account
   - Copy your API key

3. Configure API Key:
   - Open `src/hooks/useWeather.ts`
   - Replace `'your_openweathermap_api_key_here'` with your actual API key

### Running the App

Start the development server:
```bash
npm run dev
```

The app will open automatically at `http://localhost:3000`

## Project Structure

```
src/
├── components/      # React components
│   ├── SearchBar.tsx
│   ├── CurrentWeather.tsx
│   └── Forecast.tsx
├── hooks/          # Custom React hooks
│   └── useWeather.ts
├── types/          # TypeScript type definitions
│   └── weather.ts
├── App.tsx         # Main app component
└── main.tsx        # Entry point
```

## Technologies Used

- **React** - UI library
- **TypeScript** - Type-safe JavaScript
- **Vite** - Fast build tool
- **Tailwind CSS** - Utility-first CSS framework
- **Axios** - HTTP client for API requests
- **OpenWeatherMap API** - Weather data provider

## Available Scripts

- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm run preview` - Preview production build

## License

MIT
