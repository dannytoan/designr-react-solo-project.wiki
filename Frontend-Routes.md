### Navigation Bar
* Links
  * `/login` Opens Login Modal
  * `/signup` Navigate to Sign Up page if user is not logged in
  * `/collections` Navigate to Collections page view all collections if user is logged in
  * `/photos` Navigate to Photos page to view all photos if user is logged in
* API Routes
  * GET `/api/login` View login page
  * POST `/api/login` Login as an existing user
  * GET `/api/signup` View signup page
  * POST `/api/signup` Sign up for an account

# /welcome
### Splash Page
* API Routes
  * GET `/api/login` View login page
  * POST `/api/login` Login as an existing user
  * GET `/api/signup` View signup page
  * POST `/api/signup` Sign up for an account


# /photos
### Photos
* Links
  * `/photo/:id` Navigate to a selected photo
* API Routes
  * GET `/api/photos`  View all photos
  * POST `/api/photos` Submit a new photo
  * DELETE `/api/photo/:photoId` Delete a photo

# /photo/:id
### Photo Detail
* API Routes
  * GET `/api/photo/:id`  View the selected photo
  * DELETE `/api/photo/:id`  Delete the selected photo
  * PUT `/api/photo/:id`  Update the selected photo's description
  * POST `/api/comments` Create a comment (Bonus)
  * DELETE `/api/comments` Delete a comment (Bonus)

# /collections
### Collections (Albums)
* Links
  * `/collections/:collectionId` Navigate to a specific collection
* API Routes
  * GET `/api/collections`  View your collections
  * POST `/api/collections`  Create a new collection
  * PUT `/api/collection/:collectionId`  Update a collection's name/description (Bonus, Priority 1)

# /collection/:id
### Collection Detail
  * GET `/api/:collectionId` View a collection
  * DELETE `/api/:collectionId` Delete a collection
  * DELETE `/api/:collectionId/:photoId` Delete a photo from a collection (Bonus, Priority 2)
  * PUT `/api/:collectionId/` Update a collection's name/description (Bonus, Priority 3)