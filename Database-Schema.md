![](https://media.tenor.com/EFDwfjT2GuQAAAAM/spinning-cat.gif)
### Purpose
SafeNest's Firestore database is designed to efficiently manage and support various functionalities essential for user experience and app performance. The user collection is for handling authentication, storing personal information, and managing user preferences, ensuring a personalized and secure experience for each user. The listings collection is for the querying and retrieval of rental listings, providing users with relevant property information. Additionally, we are in the process of implementing a messages collection to enable seamless communication between tenants and landlords, enhancing interaction and engagement within the app. This structured approach ensures that our database is scalable, maintainable, and capable of supporting future enhancements.

### Database Diagram
```mermaid
flowchart LR
 subgraph subGraph0["Listings Collection"]
    direction TB
        A["Rental Listings Documents"]
        B["Area"]
        C["Bathroom"]
        D["Bedroom"]
        E["City"]
        F["Latitude"]
        G["Longitude"]
        H["Lot Area"]
        I["Rent Estimate"]
        J["State"]
        K["Street"]
        L["Zip Code"]
  end
 subgraph subGraph1["Users Collection"]
    direction TB
        AA["Users Documents"]
        BB["Birth Date"]
        CC["Created Time"]
        DD["Display Name"]
        EE["Email"]
        FF["Phone Number"]
        GG["Photo URL"]
        HH["UID"]
        JJ["Saved Listings"]
  end
    A --- B
    B --- C
    C --- D
    D --- E
    E --- F
    F --- G
    G --- H
    H --- I
    I --- J
    J --- K
    K --- L
    AA --- BB
    BB --- CC
    CC --- DD
    DD --- EE
    EE --- FF
    FF --- GG
    GG --- HH
    HH --- JJ
    subGraph1 --- subGraph0

    style subGraph0 fill:#BBDEFB
    style subGraph1 stroke:none,fill:#E1BEE7
```

### Collections and Documents
The user collection in our Firestore database contains documents that store user information, with birth date, created time, display name, email, phone number, photo URL, UID, and saved listings being included. These fields ensure that each user’s profile is custom tailored to their needs, while still allowing authentication and user management. On the other hand, the listings collection is designed to store detailed information about rental properties. Each document within this collection includes area, bathroom count, bedroom count, city, latitude, longitude, lot area, rent estimate, state, street, and zip code. This detailed structure allows for efficient querying and retrieval of property listings, providing users with accurate and relevant rental information. These listing documents are saved and referenced within the saved listings documents in the user collection.

### Fields and Data Types
In our Firestore database, each document within the user collection contains fields with specific data types to store user information. The data types for each field are as follows, birth date (timestamp), created time (timestamp), display name (string), email (string), phone number (string), photo URL (string), UID (string), and saved listings (array of references to listing documents). This structure ensures that user data is stored in a clear and concise manner. Similarly, documents in the listings collection contain fields with data types as follows, area (number), bathroom count (number), bedroom count (number), city (string), latitude (number), longitude (number), lot area (number), rent estimate (number), state (string), street (string), and zip code (string). These fields and their respective data types allow for efficient querying and retrieval of rental property information, ensuring that users receive accurate and relevant data.

### JSON Schema
### Users Collection Schema:  
{  
  "type": "object",  
  "properties": {  
    "birth_date": { "type": "string", "format": "date-time" },  
    "created_time": { "type": "string", "format": "date-time" },  
    "display_name": { "type": "string" },  
    "email": { "type": "string", "format": "email" },  
    "phone_number": { "type": "string" },  
    "photo_url": { "type": "string", "format": "uri" },  
    "uid": { "type": "string" },  
    "saved_listings": {  
      "type": "array",  
      "items": { "type": "string" }  
    }  
  },  
  "required": [  
    "birth_date",  
    "created_time",  
    "display_name",  
    "email",  
    "uid"  
  ]  
}  

### Rental Listings Collection Schema:  
{  
  "type": "object",  
  "properties": {  
    "area": { "type": "number" },  
    "bathroom": { "type": "number" },  
    "bedroom": { "type": "number" },  
    "city": { "type": "string" },  
    "latitude": { "type": "number", "minimum": -90, "maximum": 90 },  
    "listed_price": { "type": "number" },  
    "longitude": { "type": "number", "minimum": -180, "maximum": 180 },  
    "lot_area": { "type": "number" },  
    "market_estimate": { "type": "number" },  
    "pp_sq": { "type": "number" },  
    "rent_estimate": { "type": "number" },  
    "state": { "type": "string" },  
    "street": { "type": "string" },  
    "zipcode": { "type": "string" }  
  },  
  "required": [  
    "area",  
    "bathroom",  
    "bedroom",  
    "city",  
    "latitude",  
    "listed_price",  
    "longitude",  
    "lot_area",  
    "market_estimate",  
    "pp_sq",  
    "rent_estimate",  
    "state",  
    "street",  
    "zipcode"  
  ]  
}  


[Next page](https://github.com/Kacperkur/SafeNest/wiki/Metrics)