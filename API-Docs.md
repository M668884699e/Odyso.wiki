# Odyso API Documentation

## Users

- **GET** - `/api/users`
  - Get all users.
- **GET** - `/api/users/current`
  - Get currently authenticated user's details.
- **POST** - `/api/users/login`
  - Authenticate and log in a user.
- **POST** - `/api/users/signup`
  - Register a new user.
- **PUT** - `/api/users`
  - Update the current user's profile information.
- **DELETE** - `/api/users`
  - Delete the currently authenticated user's account.

## Itineraries

- **GET** - `/api/itineraries`
  - Retrieve all available itineraries.
- **GET** - `/api/itineraries/user`
  - Retrieve itineraries created by the current user.
- **GET** - `/api/itineraries/:itineraryId`
  - Get details of a specific itinerary by its ID.
- **POST** - `/api/itineraries`
  - Create a new itinerary.
- **PUT** - `/api/itineraries/:itineraryId`
  - Update an existing itinerary by its ID.
- **DELETE** - `/api/itineraries/:itineraryId`
  - Delete an itinerary by its ID.

## Budget Calculator

- **POST** - `/api/budget-calc`
  - Calculate budget based on inputted activities, accommodations, and meals.
- **GET** - `/api/budget-calc/user`
  - Retrieve the current user's saved budget calculations.
- **PUT** - `/api/budget-calc/:calcId`
  - Update a saved budget calculation by its ID.
- **DELETE** - `/api/budget-calc/:calcId`
  - Delete a saved budget calculation by its ID.

## Recommendations

- **GET** - `/api/recommendations`
  - Get personalized itinerary recommendations based on user preferences.
- **POST** - `/api/recommendations/upvote/:itineraryId`
  - Upvote a specific itinerary, influencing the recommendation system.

## Safety & Security

- **GET** - `/api/safety/routes`
  - Get recommended safe routes for a specific location.
- **GET** - `/api/safety/emergency-contacts`
  - Retrieve local emergency contacts for a given destination.

## Community

- **GET** - `/api/community/discussions`
  - Retrieve all community discussions.
- **POST** - `/api/community/discussions`
  - Start a new discussion topic.
- **GET** - `/api/community/questions`
  - Retrieve all user questions related to itineraries or destinations.
- **POST** - `/api/community/questions`
  - Ask a new question.
