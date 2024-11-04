![](https://i.imgur.com/E6lEt6I.gif)
### Purpose
The structure and components of this app are as follows. Within the frontend, FlutterFlow was utilized to provide UI / UX components We were able to use customizable widgets such as text fields, containers, buttons, and more. For the backend, we utilized Firebase and Firestore, and multiple API calls. Firebase and Firestore were used for user authentication and the database. API calls were made to Google to access features of their Google Maps API like the actual map functionality, geolocation, etc...

### Architecture Diagram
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
```  
### Frontend Architecture

### Backend Architecture

[Next Page](https://github.com/Kacperkur/SafeNest/wiki/UX-Flow)