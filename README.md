# 🌤️ Weather Forecast Mobile Application

![Android](https://img.shields.io/badge/Android-3DDC84?style=flat&logo=android&logoColor=white)
![API](https://img.shields.io/badge/API-21+-blue)
![Status](https://img.shields.io/badge/Status-Active-brightgreen)

## 📋 Overview

A feature-rich Android weather forecasting application providing real-time weather data, location-based services, detailed forecasts, and weather alerts. Built with modern Android development practices and responsive design.

### 🎯 Key Features

✅ **Real-Time Weather Data**
- Current weather conditions
- Temperature, humidity, wind speed
- UV index and air quality
- Visibility and pressure metrics

✅ **Weather Forecasting**
- 7-day weather forecast
- Hourly forecasts
- Severe weather alerts
- Precipitation probability

✅ **Location Services**
- Current location weather
- Multiple location tracking
- Location search functionality
- Favorite locations management
- Geolocation-based forecasts

✅ **User Interface**
- Material Design implementation
- Responsive layouts
- Dark mode support
- Beautiful weather animations
- Interactive weather maps

✅ **Data Persistence**
- Offline mode support
- Cache management
- Saved preferences
- Location history

---

## 🛠️ Tech Stack

| Component | Technology |
|-----------|------------|
| **Platform** | Android 5.0+ (API 21) |
| **Architecture** | MVVM |
| **Networking** | Retrofit + OkHttp |
| **Location** | Google Play Services Location |
| **Database** | SQLite + Room |
| **Async** | Coroutines |
| **Dependency Injection** | Hilt |
| **Weather API** | OpenWeatherMap / Weather API |

---

## 🚀 Installation & Setup

### Prerequisites
- Android Studio 4.0+
- Android SDK 21+
- Weather API key (from [openweathermap.org](https://openweathermap.org/api) or [weatherapi.com](https://www.weatherapi.com/))
- Google Play Services

### Configuration

```bash
# Clone repository
git clone https://github.com/Ramana116/Weather-App.git
cd Weather-App

# Add API key to local.properties
echo "weather.api.key=YOUR_API_KEY_HERE" >> local.properties
echo "google.maps.key=YOUR_GOOGLE_MAPS_KEY_HERE" >> local.properties
```

### Build & Run

```bash
# Build the project
./gradlew build

# Run on emulator/device
./gradlew installDebug

# Create release APK
./gradlew assembleRelease
```

---

## 📁 Project Structure

```
Weather-App/
├── app/
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/com/ramana/weatherapp/
│   │   │   │   ├── ui/
│   │   │   │   │   ├── MainActivity.kt
│   │   │   │   │   ├── fragments/
│   │   │   │   │   │   ├── CurrentWeatherFragment.kt
│   │   │   │   │   │   ├── ForecastFragment.kt
│   │   │   │   │   │   ├── LocationsFragment.kt
│   │   │   │   │   │   └── SettingsFragment.kt
│   │   │   │   │   │
│   │   │   │   │   └── adapters/
│   │   │   │   │       ├── ForecastAdapter.kt
│   │   │   │   │       ├── HourlyAdapter.kt
│   │   │   │   │       └── LocationAdapter.kt
│   │   │   │   │
│   │   │   │   ├── viewmodel/
│   │   │   │   │   ├── WeatherViewModel.kt
│   │   │   │   │   ├── ForecastViewModel.kt
│   │   │   │   │   └── LocationViewModel.kt
│   │   │   │   │
│   │   │   │   ├── repository/
│   │   │   │   │   ├── WeatherRepository.kt
│   │   │   │   │   └── LocationRepository.kt
│   │   │   │   │
│   │   │   │   ├── api/
│   │   │   │   │   ├── WeatherApiService.kt
│   │   │   │   │   └── ApiInterceptor.kt
│   │   │   │   │
│   │   │   │   ├── database/
│   │   │   │   │   ├── WeatherDatabase.kt
│   │   │   │   │   ├── LocationDao.kt
│   │   │   │   │   └── models/
│   │   │   │   │       ├── Location.kt
│   │   │   │   │       ├── Weather.kt
│   │   │   │   │       └── Forecast.kt
│   │   │   │   │
│   │   │   │   ├── services/
│   │   │   │   │   ├── LocationService.kt
│   │   │   │   │   └── WeatherNotificationService.kt
│   │   │   │   │
│   │   │   │   ├── utils/
│   │   │   │   │   ├── Constants.kt
│   │   │   │   │   ├── LocationUtils.kt
│   │   │   │   │   ├── DateUtils.kt
│   │   │   │   │   └── PermissionUtils.kt
│   │   │   │   │
│   │   │   │   └── di/
│   │   │   │       ├── NetworkModule.kt
│   │   │   │       ├── RepositoryModule.kt
│   │   │   │       └── LocationModule.kt
│   │   │   │
│   │   │   ├── res/
│   │   │   │   ├── layout/
│   │   │   │   │   ├── activity_main.xml
│   │   │   │   │   ├── fragment_current_weather.xml
│   │   │   │   │   ├── fragment_forecast.xml
│   │   │   │   │   ├── fragment_locations.xml
│   │   │   │   │   ├── item_forecast.xml
│   │   │   │   │   └── item_location.xml
│   │   │   │   │
│   │   │   │   ├── values/
│   │   │   │   │   ├── colors.xml
│   │   │   │   │   ├── strings.xml
│   │   │   │   │   └── styles.xml
│   │   │   │   │
│   │   │   │   ├── drawable/
│   │   │   │   │   ├── ic_sunny.xml
│   │   │   │   │   ├── ic_rainy.xml
│   │   │   │   │   └── ic_cloudy.xml
│   │   │   │   │
│   │   │   │   └── menu/
│   │   │   │       └── menu_main.xml
│   │   │   │
│   │   │   └── AndroidManifest.xml
│   │   │
│   │   └── test/
│   │       ├── WeatherViewModelTest.kt
│   │       ├── WeatherRepositoryTest.kt
│   │       └── LocationServiceTest.kt
│   │
│   ├── build.gradle
│   └── proguard-rules.pro
│
├── build.gradle
├── settings.gradle
└── README.md
```

---

## 📚 API Integration

### OpenWeatherMap API Endpoints

```kotlin
// Current weather
GET /weather?lat={lat}&lon={lon}&appid={api_key}

// Weather forecast
GET /forecast?lat={lat}&lon={lon}&appid={api_key}

// One Call API (comprehensive)
GET /onecall?lat={lat}&lon={lon}&appid={api_key}

// City search
GET /geo/1.0/direct?q={city_name}&appid={api_key}
```

---

## 💻 Core Features Implementation

### 1. Current Weather
```kotlin
// Fetch current weather
fun getCurrentWeather(latitude: Double, longitude: Double): LiveData<Weather> {
    return weatherRepository.getWeather(latitude, longitude)
}
```

### 2. Location-Based Services
```kotlin
// Get user location
fun getCurrentLocation(): LiveData<Location> {
    return locationRepository.getCurrentLocation()
}

// Add favorite location
fun addFavoriteLocation(location: Location) {
    viewModelScope.launch {
        locationRepository.addLocation(location)
    }
}
```

### 3. Weather Forecast
```kotlin
// Get 7-day forecast
fun getForecast(latitude: Double, longitude: Double): LiveData<List<Forecast>> {
    return weatherRepository.getForecast(latitude, longitude)
}

// Get hourly forecast
fun getHourlyForecast(latitude: Double, longitude: Double): LiveData<List<Forecast>> {
    return weatherRepository.getHourlyForecast(latitude, longitude)
}
```

### 4. Notifications
```kotlin
// Send weather alert
fun sendWeatherAlert(weather: Weather) {
    if (weather.isSevereWeather) {
        notificationService.sendAlert(weather)
    }
}
```

---

## 🧪 Testing

```bash
# Unit tests
./gradlew test

# Instrumented tests
./gradlew connectedAndroidTest

# Test coverage report
./gradlew testDebugUnitTestCoverage
```

---

## 🔒 Permissions

```xml
<!-- AndroidManifest.xml -->
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
```

---

## 📱 Screenshots

[Add screenshots showing:]
- Current weather display
- Hourly forecast view
- 7-day forecast
- Multiple locations
- Settings screen
- Dark mode theme

---

## 🚀 Build & Release

```bash
# Debug build
./gradlew assembleDebug

# Release build
./gradlew assembleRelease

# Generate signed APK
./gradlew bundleRelease
```

---

## 📈 Performance Features

- Weather data caching with 30-minute refresh intervals
- Efficient location services usage
- Battery-optimized background updates
- Image caching and compression
- Minimal data usage mode
- Offline-first approach

---

## 🎨 Design Highlights

- Material Design 3 implementation
- Smooth weather animations
- Adaptive color themes
- Responsive layouts for all screen sizes
- Accessible UI components
- Beautiful weather condition icons

---

## 📝 License

MIT License - see [LICENSE](LICENSE) for details.

---

## 👤 Author

**Ramana** - Mobile Developer
- GitHub: [@Ramana116](https://github.com/Ramana116)

---

## 🎓 Learning Outcomes

This project demonstrates:
- ✅ Location services implementation
- ✅ Real-time data synchronization
- ✅ MVVM architecture patterns
- ✅ Third-party API integration
- ✅ Background services
- ✅ Material Design implementation
- ✅ User permissions handling
- ✅ Data caching strategies

---

## 🚀 Future Enhancements

- [ ] Severe weather alerts
- [ ] Air quality index
- [ ] Pollen count information
- [ ] Earthquake detection
- [ ] Weather-based notifications
- [ ] Widget support
- [ ] Wearable app support
- [ ] Multiple language support

---

**Last Updated:** June 2026
**Status:** Production Ready ✅
