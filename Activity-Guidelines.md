# Kotlin:

## 1. List of Performance Points of Failure (PPoF):

### 1. HTTP Requests

External API requests to fetch news articles
Authentication and registration requests for users
Backend calls for article ratings, comments, and credibility scores
Data synchronization between device and server
Loading multimedia content from remote URLs

### 2. Local I/O Access

Reading/writing to local storage (user preferences, article cache)
Local database access (SQLite/Room) for offline saved articles
Image and content caching operations
Saving application state during configuration changes

### 3. Long Tasks Running Locally

Calculating aggregate scores and ratings
Filtering and searching through large article lists
Text processing (HTML parsing,etc)
Sorting operations on news lists

### 4. Painting Data to Scrollable Lists

RecyclerView/ListView with news articles
Rendering lists with images, titles, ratings, and metadata
Dynamic UI updates when ratings or comments change
Infinite scroll/pagination when loading more articles
Complex views with multiple elements per item (image, text, etc)

### 5. Bitmaps Usage

Loading article images from URLs
News thumbnails in lists
User profile pictures
Handling multiple image resolutions
Image caching in memory and disk (using libraries like Picasso)

### 6. Additional Critical Operations

Real-time processing of credibility updates
Data synchronization when app returns from background
Activity/Fragment lifecycle management (onCreate, onResume, onPause)
Push notifications about trending news or ratings
Real-time search operations as user types

## 2. Locations in the code involved with Performance Points of Failure (PPoF):

### 1. HTTP Requests.

<img width="1813" height="1002" alt="image" src="https://github.com/user-attachments/assets/befc2c0e-924b-4691-8125-e84e5f745fb6" />

### 2. Local I/O Access.

### 3. Long Tasks Running Locally.

### 4. Painting Data to Scrollable Lists
<img width="1866" height="1094" alt="image" src="https://github.com/user-attachments/assets/191c2b89-e8ab-4b64-b399-a963477fc5a5" />


### 5. Bitmaps Usage

<img width="1863" height="1090" alt="image" src="https://github.com/user-attachments/assets/e13882ba-e8ef-48d0-ba4c-9a7f90e3d15b" />


### 6. Additional Critical Operations


