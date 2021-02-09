Prefix | Verb | URI Pattern | Controller#Action
---------:|:------:|------------------------------------|------------------
root      | GET    | /                                  | static_pages#root
api_users | GET    | /api/users                         | api/users#index
          | POST   | /api/users                         | api/users#create
api_posts | GET    | /api/posts                         | api/posts#index
          | POST   | /api/posts                         | api/posts#create
api_post  | GET    | /api/posts/:id                     | api/posts#show
          | DELETE | /api/posts/:id                     | api/posts#destroy
api_likes | GET    | /api/posts/:post_id/likes          | api/likes#index
          | POST   | /api/posts/:post_id/likes          | api/likes#create
api_like  | DELETE | /api/posts/:post_id/likes/:like_id | api/likes#destroy

(to be continued)
