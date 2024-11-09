![](https://media.tenor.com/7t63GFnoIPUAAAAM/huh-cat-huh-m4rtin.gif)
### Purpose
The app uses several APIs and cloud services to enhance its functionality. Primarily, it utilizes the Google Maps APIs to provide location-based services, such as geocoding, reverse geocoding, and displaying maps. These APIs are accessed via HTTP requests, typically using GET methods, and the data is returned in JSON format. Additionally, the app queries Firestore to store and retrieve user data, and other relevant information. Firestore interactions are performed using RESTful API calls, with data exchanged in JSON format. As of now, the app does not implement any custom cloud functions, but future updates may include such functionalities to further extend the app’s capabilities.

### API Endpoints
In our FlutterFlow app, we utilize the Google Maps API to provide location-based services. Specifically, we implement a search bar that allows users to enter a location name and navigate to that location on the map. To achieve this, we use the Geocoding API endpoint (https://maps.googleapis.com/maps/api/geocode/json) to convert the entered location name into geographic coordinates. This request is made using the GET method, with parameters including the address and our API key. 

### Request and Response Formats
When interacting with the Google Maps Geocoding API, the expected request format includes specific headers, parameters, and body content. The request is made using the GET method to the endpoint https://maps.googleapis.com/maps/api/geocode/json. Required parameters include address, which specifies the location to be geocoded, and key, which is the API key for authentication. The request headers typically include Content-Type: application/json. The response from the API is in JSON format and includes various fields such as results and status. The results field contains an array of geocoded address information, while the status field indicates the success or failure of the request. Below is an example JSON schema for the response:  
  
{  
  "results": [  
    {  
      "address_components": [  
        {  
          "long_name": "1600",  
          "short_name": "1600",  
          "types": ["street_number"]  
        },  
        {  
          "long_name": "Amphitheatre Parkway",  
          "short_name": "Amphitheatre Pkwy",  
          "types": ["route"]  
        },  
        {  
          "long_name": "Mountain View",  
          "short_name": "Mountain View",  
          "types": ["locality", "political"]  
        },  
        {  
          "long_name": "Santa Clara County",  
          "short_name": "Santa Clara County",  
          "types": ["administrative_area_level_2", "political"]  
        },  
        {  
          "long_name": "California",  
          "short_name": "CA",  
          "types": ["administrative_area_level_1", "political"]  
        },   
        {  
          "long_name": "United States",  
          "short_name": "US",  
          "types": ["country", "political"]  
        },  
        {  
          "long_name": "94043",  
          "short_name": "94043",  
          "types": ["postal_code"]  
        }  
      ],  
      "formatted_address": "1600 Amphitheatre Parkway, Mountain View, CA 94043, USA",  
      "geometry": {  
        "location": {  
          "lat": 37.4224764,  
          "lng": -122.0842499  
        },  
        "location_type": "ROOFTOP",  
        "viewport": {  
          "northeast": {  
            "lat": 37.4238253802915,  
            "lng": -122.0829009197085  
          },  
          "southwest": {  
            "lat": 37.4211274197085,  
            "lng": -122.0855988802915  
          }  
        }  
      },  
      "place_id": "ChIJ2eUgeAK6j4ARbn5u_wAGqWA",  
      "types": ["street_address"]  
    }  
  ],  
  "status": "OK"  
}  

### Authentication
At present, SafeNest exclusively utilizes Google’s API keys for authentication purposes. These keys are essential for accessing various Google services, such as the Google Maps API and Firestore. We plan to implement restrictions on these keys to limit their usage to specific IP addresses, referrer URLs, or mobile applications. The keys are securely stored within the app’s configuration settings and are not hard-coded into the source code, preventing unauthorized access and potential misuse. 

[Next Page](https://github.com/Kacperkur/SafeNest/wiki/Backend-Services)