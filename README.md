import sys
import requests

API_KEY = "YOUR_API_KEY_HERE"
BASE_URL = "https://openweathermap.org"

def get_weather(city_name):
    params = {
        "q": city_name,
        "appid": API_KEY,
        "units": "metric" 
    }
    try:
        response = requests.get(BASE_URL, params=params)
        if response.status_code == 404:
            print(f"❌ Error: City '{city_name}' not found.")
            return
        elif response.status_code == 401:
            print("❌ Error: Invalid API key.")
            return
            
        response.raise_for_status()
        data = response.json()
        
        print("\n" + "="*35)
        print(f" 🌍 WEATHER REPORT: {data['name']}, {data['sys']['country']}")
        print("="*35)
        print(f" Condition   : {data['weather'][0]['description'].title()}")
        print(f" Temperature : {data['main']['temp']}°C")
        print(f" Feels Like  : {data['main']['feels_like']}°C")
        print(f" Humidity    : {data['main']['humidity']}%")
        print(f" Wind Speed  : {data['wind']['speed']} m/s")
        print("="*35 + "\n")

    except requests.exceptions.RequestException as e:
        print(f"⚠️ Network error: {e}")

if __name__ == "__main__":
    city = " ".join(sys.argv[1:]) if len(sys.argv) > 1 else input("Enter city name: ")
    if city.strip():
        get_weather(city)








***output***
$ python weather.py London

===================================
 🌍 WEATHER REPORT: London, GB
===================================
 Condition   : Broken Clouds
 Temperature : 15.3°C
 Feels Like  : 14.8°C
 Humidity    : 72%
 Wind Speed  : 4.1 m/s
===================================
