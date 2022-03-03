# Welcome to wiki page of application for reservation tickets or events.

## General description:
### Application description:
> API application where you can register your event-place and create events. Public users can get information about events and make reservation for them.

### User story:
>I want to have preview, to search or filter places and events and make reservation for one or more event. 

### Admin story:
>I want to preview all actions in application. I want to create places and events for other users. I want to have option delete and edit all data in application and have history information of it.
***
## Functional description
### Architecture
> Application is build based on multi-layer architecture. See structure bellow:

![image](https://user-images.githubusercontent.com/26827114/156608838-7992f9d2-94c8-4127-a374-7906cfbd357a.png)
* API - Entry point to system. All controllers with methods are defined/configured here
* Application - Business logic layer - definition of all usecases in system
* Implementation - Implementation layer for all usecases
* Domain - Layer where all domain objects are defined
* DataAccess - Connection to database, configuration for database
### Functions
1. CRUD operations for Users
2. CRUD operations for Roles
3. Add Roles to Users in junction table - UserRoles
4. CRUD operations for Location
5. CRUD operations for Places - add Location with adding place, add seats or tables
6. CRUD operations for Events
7. CRUD operations for Reservations - assign Seat or tables to reservation using junction table - SeatTableReservations
8. Save all actions to DB - Audit table
9. Preview/filter of API requests to system
10. Send confirmation e-mail after registration new user.
11. Login with username and password. Generate jwt token if credentials are ok.
12. Interrupt all requests sent to system and check whether they have valid token.
13. Allow actions only if user has a valid role for that action
14. Validate all critical params sent to system(Fluent validation)
15. Map domain objects to DTO objects and opposite using AutoMapper
16. Preview/test all API methods using Swagger UI
17. Exposed method for creating initial DB data(Find url bellow)
### Database diagram:

<img width="670" alt="diagramDB" src="https://user-images.githubusercontent.com/26827114/156602408-7a3b540f-fc82-4c05-8373-dea0bee622ae.png">

### API url for initial data:
> http://localhost:5000/api/FakeData -> GET method

