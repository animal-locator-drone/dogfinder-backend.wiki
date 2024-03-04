# Proposed Design and Implementation

## Design

1. The over all design is as follows.
   1. The web server will provide a simple REST API for the frontend app to talk the rest of the system as needed  
   2. This includes
      1. Getting information about the mission and pet finding to the frontend app for user consumption
      2. Selecting mission plans and parameters for finding dogs.
      3. Saving any necessary persistent data to the database.

## Implementation

1. The proposed implementation is to create it using FastAPI, an easy to adopt python web framework designed for quickly creating web APIs.
   1. The reason for this choice as opposed to other options FastAPI is
      1. Very modern
      2. Easy to learn and use
      3. Very performant
      4. Supports type checking and data validation making long term development smooth
      5. Production ready from the get-go
   2. <https://fastapi.tiangolo.com/>
   3. Why not Flask?
      1. good but its more complex and harder to learn than fastAPI
      2. kinda old
      3. Not production ready without some extra work
   4. Why not Django?
      1. Django is more of an end to end solution for large web apps.
      2. Takes time to learn and adopt
      3. We need something simple for a small component to interface with other components.
