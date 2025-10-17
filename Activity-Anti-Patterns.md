### 1. Identify single points of failure (SPoF) in your app

Single points of failure occur whenever the app depends on network connectivity to function properly. For each SPoF, you need to identify the connectivity scenario where it happens, describe the event that triggers it, define how the system should respond, identify possible antipatterns to avoid (such as blocked app, stuck progress bar, non-informative messages, or lost content), select an appropriate caching and retrieving strategy from the six available options, and specify the storage type and data type that will be used to handle the offline scenario gracefully.

### 2. What features will require an offline experience?

* Reading previously saved articles
* Viewing cached content
* Saving review drafts pending submission
* Access to previously downloaded data

### 3. Storage limitations in the device

For our Android, we have several options including Shared Preferences for simple key-value pairs, Room or SQLite for structured relational data and Files for larger content. We need to evaluate the available space on the device, implement a data expiration policy to prevent unlimited growth and prioritize which data to keep locally based on its importance to the user experience, ensuring the most critical content is always available offline without consuming the device storage.

### 4. The offline/fallback resources to be used (e.g., images)


* Images from articles or essential UI
* Static assets (icons, logos)
* Basic data for navigation
* Generic fallback when both cache and network fail 

### 5. What is going to happen the first time the user opens our app?
The first time a user opens our app, we need to implement a data fetching strategy that determines how initial content is loaded. For our app, the initial launch should handle authentication and download recent or bookmarked articles, establishing the baseline cache that enables offline functionality for future sessions.

### 6. Data expiration policy
Our app's data expiration policy defines when cached data should be refreshed or considered stale. We can implement a fixed time-based approach where data updates every X minutes or hours, make it user-configurable through settings allowing users to control update frequency, use push notifications where the backend server notifies our app when new data is available, or combine multiple approaches. For example, articles could automatically update every 24 hours or whenever our app is opened with an active connection, ensuring users have reasonably current content while minimizing unnecessary data transfers and battery consumption.

### 7. How are we going to detect eventual connectivity events?
We can use on-demand verification by checking ConnectivityManager before performing network operations, implement a background service to continuously monitor connectivity changes, or register a NetworkCallback to listen for system network change events. So we can combine both methods: verify connectivity on-demand before critical network operations to avoid failures, and maintain a listener for automatic detection of connectivity changes so our app can immediately sync pending data or update its UI when connection is restored or lost.