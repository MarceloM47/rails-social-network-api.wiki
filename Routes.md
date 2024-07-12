# Configuring Routes in Rails

Routes in a Rails application define how HTTP requests are mapped to controller actions. They are configured in the `config/routes.rb` file. Below is a simplified example:

### routes.rb

```ruby
Rails.application.routes.draw do
  root "posts#index"

  namespace :api do
    namespace :v1 do
      resources :posts do
        resource :like, only: [:create, :destroy]
        get 'likes_count', to: 'likes#likes_count'
      end
      
      resources :users, only: [:show] do
        member do
          post 'follow', to: 'follows#follow'
          delete 'unfollow', to: 'follows#unfollow'
          get 'follows', to: 'follows#index'
        end

        collection do
          post 'login', to: 'authentication#login'
          post 'register', to: 'authentication#register'
        end
      end 
    end
  end
end
```

* **Root Route:** root "posts#index" sets the root of your application to the index action of PostsController.

* **Namespace:** namespace :api and namespace :v1 group API-related routes under /api/v1.

* **Resources:** Generates routes for CRUD operations on posts.

* **Nested Resources:** You can nest resources within each other to express hierarchical relationships. For example, resources :posts nests resource :like under it, allowing routes like /posts/:post_id/like.

* **Member Routes (member):** Member routes operate on individual resources identified by their ID. They are defined using member do ... end. Example:

```ruby
resources :users, only: [:show] do
  member do
  get 'follows', to: 'follows#index' # Generates /users/:id/follows
end
```

* **Collection Routes (collection):** Collection routes operate on the entire collection of resources. They are useful for actions that don't require a specific resource ID. They are defined using collection do ... end. Example:

```ruby
resources :users, only: [:show] do
  collection do
    post 'login', to: 'authentication#login' # Generates /users/login
  end
end
```