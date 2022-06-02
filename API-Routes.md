This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## User Authentication
* Users can sign up for a new account through a modal.
  * `POST /api/users`

* Users can log in to an existing account through a modal.
  * `POST /api/session`

* A user who is currently logged in can choose to log out.
  * `DELETE /api/session`

## Breweries
* Any user can view all breweries. A logged in business user can create breweries, update brewery details for breweries they have created, and delete breweries they have created without causing a refresh/redirect.
  * `GET /api/breweries`
  * `GET /api/breweries/:id`
  * `POST /api/breweries`
  * `PUT /api/breweries/:id`
  * `DELETE /api/breweries/:id`

## Beers
* Any user can view all beers. A logged in business user can create a beer, update the beer, and delete the beer without 
  causing a refresh/redirect
  * `GET /api/beers
  * `GET /api/beers/:id`
  * `POST /api/beers`
  * `PUT /api/beers/:id`
  * `DELETE /api/beers/:id`

## Check-ins/Reviews
* Any user can view check-ins/reviews. Any logged in user can create a check-in, update the check-in, and delete the 
  check-in without causing a refresh/redirect
  * `GET /api/reviews`
  * `POST /api/reviews`
  * `PUT /api/reviews/:id`
  * `DELETE /api/reviews/:id`

## Likes
* Any logged in user can add a beer or brewery to their list of favorites
  * `POST /api/beer_likes`
  * `DELETE /api/beer_likes`
  * `POST /api/brewery_likes`
  * `DELETE /api/brewery_likes`

## Profile Page 
* Users can edit their specific profile page details.
  * `PUT /api/profile/:id`

## Friendships
* Any logged in user can send add or remove a friend
  * `POST /api/friendships`
  * `DELETE /api/friendships/:id`