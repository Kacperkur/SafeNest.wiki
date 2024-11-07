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

### Fields and Data Types

### JSON Schema

[Next page](https://github.com/Kacperkur/SafeNest/wiki/Metrics)