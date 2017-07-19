As an authenticated user
I want to be able to review a movie
So that I can let others know what I thought

Acceptance Criteria:
  - User should be on a movie show page and click a link to add a review
  - User must be signed in
  - The review must have a star rating, and submission without this should result in errors
  - The review may optionally have a text body
  
As an authenticated user
I want to be able to edit a movie review
So that I can change any typos that may have occurred

Acceptance Criteria
- User should be on a movie show page and click the 'Edit' button next to the review
- User must be signed in
- User must be the creator of the review
- The review must have a star rating, and the edit submission should result in no errors
- The review may optionally have a text body

As a user
I want to view the reviews for a movie
so that I can know what others think about it

Acceptance Criteria
- User should see a list of reviews for a movie on the movie's show page
- The reviews should be displayed with the most recent first
- The reviews should show the rating, text body, and username of the reviewer

As a user
I want the ability to delete a review for a movie
So that I others may no longer view that I think of it

Acceptance Criteria
- User should be on a movie show page and click the 'Delete' button next to the review
- User must be signed in
- User must be the creator of the review