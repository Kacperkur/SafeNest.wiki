![](https://media.tenor.com/aSkdq3IU0g0AAAAM/laughing-cat.gif)
### Purpose
At present, we do not have any specific configuration made to SafeNest needs. The default configurations provided by Google Maps API are all that is used so far. Once more tailored decisions are made, they will be reflected here.

### Authentication
SafeNest uses multiple authentication methods. Users can sign up and sign in using the traditional email and password method, which is configured through Firebase Authentication. This involves setting up Firebase in the app, enabling the email/password authentication method, and implementing the necessary UI components for user registration and login. Additionally, the app supports Google authentication, allowing users to sign in with their Google accounts. This is also configured via Firebase Authentication by enabling the Google sign-in method and integrating the Google Sign-In SDK. Both authentication methods are seamlessly integrated into the app, providing users with a choice of login options. Future updates may include additional authentication methods, such as Facebook or Apple sign-in, to further enhance user convenience and security.

### Cloud Functions
At present, no cloud functions have been implemented. If this changes, it will be reflected here accordingly.

### Database Security
Firestore is the primary database used to store user documents and rental listing documents. To ensure the security and integrity of this data, we implement Firestore security rules. These rules are configured in the Firebase Console under the Firestore section. We have rules that allow users to read and write their own user documents but restrict access to other users’ documents. Similarly, for rental listing documents, we set rules that permit only authenticated users to create or modify listings, while allowing all users to read the listings. 

### Metrics / Analytics
SafeNest uses Firebase Analytics to collect and analyze various metrics that are crucial for understanding user behavior and improving the app’s performance. User retention is tracked through Firebase Analytics, which provides insights into the percentage of returning users by analyzing data from the authentication database. Click-Through Rate (CTR) is monitored by tracking user interactions along the app’s “golden path,” including events such as searches, favoriting listings, requesting applications, and initial interactions with landlords. These events are logged in Firebase Analytics, allowing us to measure user engagement at each step. Message Interaction Rate (MIR) is assessed by tracking response times to messages within the app. An A/B test can be conducted to evaluate the impact of features like read receipts on response times, with data collected and analyzed through Firebase. Finally, Net Promoter Score (NPS) is gathered by prompting users to rate their experience on a scale of 1 to 10 upon completing key actions within the app. This feedback is recorded in Firebase Analytics, providing valuable insights into user satisfaction and areas for improvement.

### Remote Configuration
Remote Configuration is not yet set up, but if we do use it then it will be reflected here accordingly.