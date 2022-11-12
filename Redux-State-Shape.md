session: {id, username, email, firstName, lastName}

spot: {id, ownerId, address, city, state, country, lat, lng, name, description, price, createdAt, updatedAt, numReviews, avgStarRating, spotImages: [{id, url, preview}], Owner: {id, firstName, lastName}}

review: {id, userId, spotId, review, stars, createdAt, updatedAt, User: {id, firstName, lastName}, ReviewImages: [{id, url}]}
  