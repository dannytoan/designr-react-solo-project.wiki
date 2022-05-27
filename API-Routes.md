## Splash Page
* GET `/api/`
  * Login
  * Signup

## Images
* GET `/api/photos`
  * View all photos
* POST `/api/photos`
  * Submit/upload a photo
* PUT `/api/photo/:id`
  * Update a photo (replace photo or edit description)
* DELETE `/api/photo/:id`
  * Delete selected photo

## Collections (Albums)
* GET `/api/collections`
  * View all collections
* GET `/api/collection/:id`
  * View selected collection
* POST `/api/collections`
  * Create a new collection
* DELETE `/api/collection/:id`
  * Delete selected collection
* PUT `/api/collection/:id` (bonus)
  * Update a selected collection

## Comments (Bonus)
* POST `/api/comments`
  * Post a comment
* DELETE `/api/comments/:commentId`
  * Delete a comment