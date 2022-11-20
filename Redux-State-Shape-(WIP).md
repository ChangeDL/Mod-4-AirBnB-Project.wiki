State Example:

* reviews: {reviews: 'reviewId' : {ReviewImages: [], User: {fistName, id, lastName}, createdAt, id, review, spotId, stars, updatedAt, userId} }

* session: {user:{email, firstName, id, lastName, username}, userReviews: {WIP}, userSpots: {WIP} }

* spots: {spots: {spotId : {address, avgRating, city, country, createdAt, description, id, lat, lng, name, ownerId, previewImage, price, state, updatedAt}}, currentSpot: {Owner:{fistName, id, lastName}, SpotImages: [{WIP}], address, avgRating, city, country, createdAt, description, id, lat, lng, name, ownerId, price, state, updatedAt}}

reviews
: 
{reviews: {…}}
session
: 
{user: {…}, userSpots: {…}, userReviews: {…}}
spots
: 
{spots: {…}, currentSpot: {…}}
![StateShapeSpots](https://user-images.githubusercontent.com/108757380/202917842-9daaf2a7-1c64-440a-9cdd-4a1a47d9d302.png)
![StateShapeSession](https://user-images.githubusercontent.com/108757380/202917844-e7b821da-d757-44bb-8326-fa8d0243bb5c.png)
![StateShapeReviews](https://user-images.githubusercontent.com/108757380/202917845-ee482f23-d360-4450-a8bd-d811fd7d995a.png)

