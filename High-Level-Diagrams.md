# Restaurant Owners 
<img width="1536" height="1024" alt="ChatGPT Image Sep 29, 2025, 04_36_53 PM" src="https://github.com/user-attachments/assets/c87bd67e-8228-43f4-883b-73c0eb1f655b" />

## Compare Monthly Sales
```mermaid
sequenceDiagram 
     actor Owner as Restaurant Owner 
     participant Client as Client Side 
     participant Server as Server Side 
     participant DB as Database 
   
     Owner->>Client: Select "Compare Monthly Sales" 
     Client->>Server: Request sales data (selected month) 
     Server->>DB: Query sales for Owner + Similar Restaurants 
     DB-->>Server: Return sales dataset 
     alt Competitor data available 
        Server-->>Client: Send processed comparison data 
        Client-->>Owner: Display chart comparing my sales to similar restaurants 
     else Competitor data missing/incomplete       
        Server-->>Client: Send "Not enough data for comparison" 
        Client-->>Owner: Display message "Not enough data for comparison"
     end
```
```mermaid
sequenceDiagram
    actor Owner as Restaurant Owner
    participant ClientUI as Client UI
    participant Server as Server Side
    participant DB as Database

    Owner->>ClientUI: Select "Compare Monthly Sales"
    ClientUI->>Server: Request sales data (selected month)
    Server->>DB: Query sales for Owner + Similar Restaurants
    DB-->>Server: Return sales dataset
    Server-->>ClientUI: Send processed comparison data OR "Not enough data"
    ClientUI-->>Owner: Display chart or message
```
## View Customer Feedback Trends
```mermaid
sequenceDiagram
    actor Owner as Restaurant Owner
    participant Client as Client Side
    participant Server as Server Side
    participant DB as Database

    Owner->>Client: Apply filters (location, cuisine, price range, date range)
    Client->>Server: Send filter parameters
    Server->>DB: Query filtered feedback
    DB-->>Server: Return filtered dataset

    alt Feedback available
        Server-->>Client: Send feedback trends
        Client-->>Owner: Display trend chart with positive/negative themes
    else No feedback available
        Server-->>Client: Send "No feedback available for this period"
        Client-->>Owner: Display message "No feedback available for this period"
    end
```

## Filter Performance Metrics
```mermaid
sequenceDiagram
    actor Owner as Restaurant Owner
    participant Client as Client Side
    participant Server as Server Side
    participant DB as Database

    Owner->>Client: Apply filters (location, cuisine, price range)
    Client->>Server: Send filter parameters
    Server->>DB: Query filtered competitor metrics
    DB-->>Server: Return filtered dataset

    alt Filtered data available
        Server-->>Client: Send updated metrics
        Client-->>Owner: Refresh dashboard with filtered competitor data
    else No matching competitors
        Server-->>Client: Send "No competitors match the selected filters"
        Client-->>Owner: Display message and empty chart
    end

    Owner->>Client: Clear filters
    Client->>Server: Request all competitor data
    Server->>DB: Query all competitor metrics
    DB-->>Server: Return full dataset
    Server-->>Client: Send full metrics
    Client-->>Owner: Refresh dashboard to show all competitor data
```
## Side-by-Side Competitor Comparison
```mermaid
sequenceDiagram
    actor Owner as Restaurant Owner
    participant Client as Client Side
    participant Server as Server Side
    participant DB as Database

    Owner->>Client: Select competitors + metrics for comparison
    Client->>Server: Request competitor comparison
    Server->>DB: Query Owner + selected competitor metrics
    DB-->>Server: Return metrics dataset

    alt Competitors matching filters
        Server-->>Client: Send formatted comparison data
        Client-->>Owner: Display side-by-side charts/tables with reviews, ratings, health scores
    else No competitors match filters
        Server-->>Client: Send "No competitors match the selected filters"
        Client-->>Owner: Display message and empty chart
    end
```

# Consumer 
<img width="1536" height="1024" alt="ChatGPT Image Sep 29, 2025, 04_38_03 PM" src="https://github.com/user-attachments/assets/bc9b1c7d-e845-452f-afac-f9a095840880" />

## Search for Restaurants by Name
```mermaid
sequenceDiagram
    actor Consumer
    participant Client as Client Side
    participant Server as Server
    participant DB as Database

    Consumer->>Client: Enter restaurant name in search bar
    Client->>Server: Send search query
    Server->>DB: Query restaurants matching name
    DB-->>Server: Return matching restaurants

    alt Matches found
        Server-->>Client: Send restaurant results
        Client-->>Consumer: Display search results with ratings/reviews
    else No matches
        Server-->>Client: Send "No restaurants found"
        Client-->>Consumer: Display message "No restaurants found"
    end
```

## Filter Restaurants
```mermaid
sequenceDiagram
    actor Consumer
    participant Client as Client Sode
    participant Server as Server
    participant DB as Database
    participant Geo as Geolocation Service

    Consumer->>Client: Apply filters (cuisine, location/distance)
    
    alt Location filter applied
        Client->>Geo: Request user's location
        Geo-->>Client: Return coordinates
        Client->>Server: Send cuisine + location + distance
    else Only cuisine filter
        Client->>Server: Send cuisine filter
    end

    Server->>DB: Query restaurants based on filters
    DB-->>Server: Return filtered results

    alt Results found
        Server-->>Client: Send filtered restaurants
        Client-->>Consumer: Display results with ratings, distance, etc.
    else No results
        Server-->>Client: Send "No restaurants match this filter"
        Client-->>Consumer: Display message
    end
```

## View Restaurant Details
```mermaid
sequenceDiagram
    actor Consumer
    participant Client as Client Side
    participant Server as Server
    participant DB as Database

    Consumer->>Client: Click on restaurant from search/filter results
    Client->>Server: Request restaurant details
    Server->>DB: Query restaurant info (name, hours, menu, contact, reviews)
    DB-->>Server: Return detailed info

    alt All details available
        Server-->>Client: Send restaurant details
        Client-->>Consumer: Display restaurant page with name, reviews, hours, location, other info
    else Some details missing
        Server-->>Client: Send available details
        Client-->>Consumer: Display available info with placeholders for missing data
    end

    Consumer->>Client: Use back button or link
    Client-->>Consumer: Navigate back to search/filter results without losing state
```

## Save Favorite Restaurants
```mermaid
sequenceDiagram
    actor Consumer
    participant Client as Client Side
    participant Server as Server
    participant DB as Database

    Consumer->>Client: Click "Follow"/"Subscribe" on restaurant details page
    Client->>Server: Send subscription request

    alt User logged in
        Server->>DB: Add restaurant to user's followed list
        DB-->>Server: Confirm subscription success
        Server-->>Client: Send confirmation
        Client-->>Consumer: Display "Restaurant added to Followed Restaurants"
    else User not logged in
        Server-->>Client: Send "Login required"
        Client-->>Consumer: Display login prompt
    end

    Consumer->>Client: Click "Unfollow" for a followed restaurant
    Client->>Server: Send unsubscribe request

    alt User logged in
        Server->>DB: Remove restaurant from followed list
        DB-->>Server: Confirm removal
        Server-->>Client: Send confirmation
        Client-->>Consumer: Display "Restaurant removed from Followed Restaurants"
        Note over Client,Consumer: Notifications for this restaurant stop
    else User not logged in
        Server-->>Client: Send "Login required"
        Client-->>Consumer: Display login prompt
    end
```

# Client
## Notification for Health Rating Change
```mermaid
sequenceDiagram
  actor Consumer as Client
  participant Client as Client Side
  participant Server as Server Side
  participant HealthData as Health Data Source
  participant DB as Database

  Consumer ->> Client: Subscribe to restaurant
  Client ->> Server: Save subscription request
  Server ->> DB: Store subscription

  HealthData ->> Server: Send updated rating
  Server ->> DB: Update restaurant rating
  Server ->> DB: Query subscribers of restaurant

  alt Subscribers exist
    Server -->> Client: Send notification with old rating & new rating
    Client -->> Consumer: Display rating change notification
  else No subscribers
    Server -->> Client: No notification sent
  end
```

## Notification when a Health Outbreak is Reported
```mermaid
sequenceDiagram
    actor Consumer as Client
    participant Client as Client Side
    participant Server as Server Side
    participant HealthData as Health Data Source
    participant DB as Database

    HealthData->>Server: Outbreak reported
    Server->>DB: Update outbreak status
    Server->>DB: Query subscribers of affected restaurant

    alt Subscribers exist
        Server-->>Client: Push urgent outbreak notification
        Client-->>Consumer: Show outbreak alert
        Consumer->>Client: Tap alert
        Client->>Server: Request outbreak details
        Server->>DB: Fetch outbreak details
        DB-->>Server: Return outbreak details
        Server-->>Client: Forward details
        Client-->>Consumer: Display outbreak information
    else No subscribers
        Server-->>Client: No notification sent
    end

    %% Edge Case: Outbreak resolved
    HealthData->>Server: Outbreak resolved
    Server->>DB: Update outbreak status
    Server->>DB: Query subscribers
    Server-->>Client: Push resolution notification
    Client-->>Consumer: Display outbreak resolved update
```
## View History of Health and Rating Change
```mermaid
sequenceDiagram
    actor Consumer as Client
    participant Client as Client Side
    participant Server as Server Side
    participant DB as Database

    Consumer->>Client: Open "Notification History"
    Client->>Server: Request history
    Server->>DB: Query health & rating history for followed restaurants
    DB-->>Server: Return history data

    alt History exists
        Server->>Client: Forward history data
        Client->>Consumer: Display history list
    else No history available
        Server->>Client: Send "No notifications available yet"
        Client->>Consumer: Display empty message
    end

    %% Optional filtering within history
    Consumer->>Client: Apply filters (date range, type)
    Client->>Server: Request filtered history
    Server->>DB: Query filtered history
    DB-->>Server: Return filtered results
    Server->>Client: Forward filtered data
    Client->>Consumer: Update history view
```