![](https://i.imgur.com/E6lEt6I.gif)
### Purpose
The structure and components of this app are as follows. Within the frontend, FlutterFlow was utilized to provide UI / UX components We were able to use customizable widgets such as text fields, containers, buttons, and more. For the backend, we utilized Firebase and Firestore, and multiple API calls. Firebase and Firestore were used for user authentication and the database. API calls were made to Google to access features of their Google Maps API like the actual map functionality, geolocation, etc...

### Architecture Diagram  
Below you will see a visualization of the basic interactions of our frontend, backend, and API calls.  

```mermaid
flowchart LR   
    subgraph Frontend["Frontend"]

        A["FlutterFlow UI"]   
        B["Widgets and Components"]  
        C["State Management"]   
        D["Logic and Actions"]  
    end  
    subgraph Backend["Backend"]

        AA["Firebase Authentication"]  
        BB["Firestore Database"]  
        CC["Cloud Functions"]  
    end  
    AAA[API Calls]  
Frontend --> Backend  
Backend --> Frontend  
A --> B   
B --> C   
C --> D   
D --> AAA   

AA -->|Authorization Data| D  
BB -->|Stored Data| C  
CC -->|Function Responses| D  

AAA --> AA   
AAA --> BB   
AAA --> CC  

style Frontend fill:#BBDEFB
style Backend stroke:none,fill:#E1BEE7
```  
### Frontend Architecture
For our frontend, we leveraged the plethora of UI / UX components available in FlutterFlow. From its library, we incorporated a variety of widgets, including layout widgets like columns, rows, and containers, as well as text widgets such as text and text fields. We also utilized interactive elements like icon buttons, regular buttons, and choice chips, along with navigation components such as TabBars and drawers. To display dynamic content, we employed list views, and for specialized functionality, we integrated a Google Maps widget. These components collectively enabled us to create a seamless and intuitive user interface, significantly enhancing the overall user experience.

### Backend Architecture
For our backend, we utilized Firebase to make way for user authentication. Firestore served as our primary database, providing real-time data synchronization and seamless integration with our frontend. This allowed us to efficiently manage and store user data, application state, and other critical information relating to rentals and crime statistics.

Additionally, we integrated the Google Maps API to enhance our application’s geolocation capabilities. This integration enabled us to provide users with accurate location-based services, such as mapping, and geocoding. Together, Firebase, Firestore, and the Google Maps API formed the backbone of our backend, ensuring a reliable and dynamic user experience.

[Next Page](https://github.com/Kacperkur/SafeNest/wiki/UX-Flow)