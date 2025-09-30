# Restaurant Owners 
<img width="1536" height="1024" alt="ChatGPT Image Sep 29, 2025, 04_36_53 PM" src="https://github.com/user-attachments/assets/c87bd67e-8228-43f4-883b-73c0eb1f655b" />

# Consumer 
<img width="1536" height="1024" alt="ChatGPT Image Sep 29, 2025, 04_38_03 PM" src="https://github.com/user-attachments/assets/bc9b1c7d-e845-452f-afac-f9a095840880" />

# Client
## Notification for Health Rating Change
```mermaid
sequenceDiagram
  actor Consumer as Consumer
  participant Client Side as Client Side
  participant Server Side as Server Side
  participant Health Data Source as Health Data Source
  participant Database as Database

  Consumer ->> Client Side: Subscribes to restaurant
  Client Side ->> Server Side: Saves subscription request
  Server Side ->> Database: Stores subscription
  Health Data Source ->> Server Side: Send updated rating
  Server Side ->> Database: Updates rating entry
  Server Side ->> Database: Query subscribers
  Server Side -->> Client Side: Send notification
  Client Side -->> Consumer: Display notification
```

## Notification when a Health Outbreak is Reported
```mermaid
sequenceDiagram
    Actor Consumer
    participant Client Side
    participant Server Side
    participant Health Data Source
    participant Database

    Health Data Source->>Server Side: Outbreak reported
    Server Side->>Database: Update outbreak status
    Sever Side->>Database: Query subscriptions
    Server Side-->>Client Side: Push urgent notification
    Client Side-->>Consumer: Show alert
    Consumer->>Client Side: Tap alert
    Client Side->>Server Side: Request outbreak details
    Server Side->>Database: Fetch details
    Database-->>Server Side: Return details
    Server Side-->>Client Side: Forward details
    Client Side-->>Consumer: Display outbreak information
```
## View History of Health and Rating Change
```mermaid
sequenceDiagram
        actor Consumer
        participant Client as Client Side
        participant Server as Server Side
        participant Database

        Consumer->>Client: Select restaurant
        Client->>Server: Request history
        Server->>Database: Query health history
        Database->>Server: Return history data
        Server->>Client: Forward results
        Client->>Consumer: Show history view
        Consumer->>Client: Apply filters
        Client->>Server: Request filtered data
        Server->>Database: Query filtered data
        Database->>Server: Return results
        Server->>Client: Forward Results
        Client->>Consumer: Update history view
```