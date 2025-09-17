# NYC Restaurant Health Inspection Explorer - System Context Analysis

## Project Overview
The NYC Restaurant Health Inspection Explorer is a web app that simplifies access to NYC restaurant inspection data through interactive charts, tables, and heatmaps. Users can search by restaurant, zip code, or cuisine to view grades, violations, and historical trends. The platform enables comparison between restaurants and offers alerts for new inspections or high-risk locations. It helps diners make safer choices and assists restaurant owners in improving compliance.

## Context Diagram
<img width="404" height="536" alt="Screenshot 2025-09-17 at 5 06 25 PM" src="https://github.com/user-attachments/assets/eaf9f6c2-4078-4463-9fbb-d2930f24123d" />

## External Actors

### Primary Users
- Restaurant Owners: Aim to understand their own compliance history, benchmark against competitors, and proactively avoid violations.
- Casual Diners: and their main goals are to compare restaurants and user reviews. 

### Secondary Users  
- Health Department Officials: and their main goals are to monitor health department violations. 

### External Systems
- NYC Open Data API: Provides official restaurant inspection results, health code violations, foodborne illness reports, and customer reviews. 

## Identified Epics
Based on our context analysis, we've identified these major functionality areas:

1. Owner: As a restaurant owner, I want insights into how my restaurant compares to others in the area, so that I can evaluate my performance and identify opportunities for improvement.
2. Consumer: As a consumer, I want to search for restaurants so that I can easily find and view their information.
3. Client: As a consumer, I want to stay informed about important changes at the restaurants I frequent, such as health outbreaks or rating updates, so that I can make safe and informed dining choices.

## Information Flows
Diners → System: Search requests, filter selections. System → Diners: Restaurant ratings, inspection histories, maps, violation reports.
Restaurant Owners → System: Access compliance records, benchmarking requests. System → Owners: Compliance summaries, violation trends, comparative analytics. Public Health Officials → System: Access for monitoring and oversight. System → Officials: Citywide dashboards, aggregated health violation patterns. NYC Open Data API → System: Restaurant inspection results and violation data feeds. 