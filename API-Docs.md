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

## Gamification and Challenges

- **GET** - `/api/gamification/badges`
  - Retrieve all badges available to be earned.
- **GET** - `/api/gamification/user-badges`
  - Get badges earned by the current user.
- **GET** - `/api/gamification/points`
  - Retrieve current user's total points.
- **POST** - `/api/gamification/points`
  - Award points to the current user based on a specific activity or milestone.

## Group Travel Mode

- **GET** - `/api/group-travel`
  - Retrieve all group travels the user is part of.
- **POST** - `/api/group-travel`
  - Create a new group travel plan.
- **GET** - `/api/group-travel/:groupId`
  - Retrieve details of a specific group travel plan.
- **PUT** - `/api/group-travel/:groupId`
  - Update details or members of a group travel plan.
- **DELETE** - `/api/group-travel/:groupId`
  - Delete a specific group travel plan.
- **GET** - `/api/group-travel/:groupId/expenses`
  - Retrieve all shared expenses for a group.
- **POST** - `/api/group-travel/:groupId/expenses`
  - Add a new shared expense.
- **PUT** - `/api/group-travel/:groupId/expenses/:expenseId`
  - Update a specific shared expense.
- **DELETE** - `/api/group-travel/:groupId/expenses/:expenseId`
  - Remove a specific shared expense.

## Personalized Daily Recommendations

- **GET** - `/api/daily-recommendations`
  - Get curated activities for the current user for the day.
- **POST** - `/api/daily-recommendations/feedback`
  - Provide feedback on a specific recommendation.

## Travel Journal Integration

- **GET** - `/api/journal/entries`
  - Retrieve all journal entries made by the current user.
- **POST** - `/api/journal/entries`
  - Add a new journal entry with multimedia support.
- **GET** - `/api/journal/entries/:entryId`
  - Get details of a specific journal entry.
- **PUT** - `/api/journal/entries/:entryId`
  - Update a specific journal entry.
- **DELETE** - `/api/journal/entries/:entryId`
  - Delete a specific journal entry.

## Augmented Reality (AR) Integration

- **GET** - `/api/ar/landmarks`
  - Retrieve available AR landmarks with historical facts and user reviews.
- **GET** - `/api/ar/landmarks/:landmarkId`
  - Get specific details about an AR landmark, including photo spot suggestions.
- **POST** - `/api/ar/reviews`
  - Submit a review for a specific AR landmark.
- **GET** - `/api/ar/reviews/:landmarkId`
  - Retrieve user reviews for a specific AR landmark.

## Local Event Calendar Integration

- **GET** - `/api/events`
  - Get a list of local events based on the user's current or planned location.
- **GET** - `/api/events/:eventId`
  - Get specific details about a local event.
- **POST** - `/api/events/notify`
  - Opt-in to get notifications for specific event types or dates.

## Interactive Learning Modules

- **GET** - `/api/learning-modules`
  - Retrieve a list of available learning modules based on location or attraction type.
- **GET** - `/api/learning-modules/:moduleId`
  - Get details of a specific learning module.
- **GET** - `/api/learning-modules/:moduleId/quizzes`
  - Retrieve available quizzes for a specific module.
- **POST** - `/api/learning-modules/:moduleId/quiz-result`
  - Submit user responses and get quiz results.