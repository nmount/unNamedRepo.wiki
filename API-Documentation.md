# API Documentation / Backend Routes

## Posts
* ```POST /api/posts```
    * Creates a new post
* ```GET /api/posts```
    * Gets posts taking location into account
* ```DELETE /api/posts/:id```
    * Deletes a post
* ```PUT /api/posts/:id```
    * Edits a post

## Comments
* ```POST /api/comments```
    * Creates a new comment
* ```GET /api/comments```
    * Gets comments from a given post
* ```DELETE /api/comments/:id```
    * Deletes a comment
* ```PUT /api/comments/:id```
    * Edits a comment
    
## Likes/Hates for Comments
* ```POST /api/comment_reaction```
    * Creates a new like_hate for a comment
* ```GET /api/comment_reaction/:id```
    * Gets likes and hates for a given comment
* ```PUT /api/comment_reaction/:id```
    * Changes like to hate or hate to like for a given comment reaction
* ```DELETE /api/comment_reaction/:id```
    * Deletes a like/hate
    
## Likes/Hates for Posts
* ```POST /api/post_reaction```
    * Creates a new like_hate for a post
* ```GET /api/post_reaction/:id```
    * Gets likes and hates for a given post
* ```PUT /api/post_reaction/:id```
    * Changes like to hate or hate to like for a given post reaction
* ```DELETE /api/post_reaction/:id```
    * Deletes a like/hate