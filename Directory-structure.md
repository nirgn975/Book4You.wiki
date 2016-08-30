# Server
  * `src/main/java/com/book4you/` - The project.
    * Entites: `Book`, `Category`, `User`, `Cart`, `Order`.
    * Core:
      * `BaseEntity` - the Base entity that every entity `extends`.
      * `CORSFilter` - Handle `CORS` and `Headers` for every response.
      * `DatabaseLoader` - Load dummy data in the Database.
      * `RepositoryConfig` - Configuration for repository.
      * `RestConfig` - Configuration for RESTful API.
      * `WebSecurityConfiguration` - Handle Web Security for all requests.
    * Utils: `Image2ByteArray` utility function to convert Image to Bytes.
  * `src/test/java/com/book4you/` - The tests.

# Client
  * `Cart` component contains the cart view, controller, service, and model.
  * `Content` component is the main component of the  app. It handle the routes and contains:
    * `add-content` component handle the routes for `addContent` and contains:
      * `add-book` component contains the view and controller for adding books.
      * `add-category` component contains the view and controller for adding categories.
      * `delete-category` component contains the view and controller for deleting categories.
      * `shared` component contains a `utils` class for helper functions.
    * `book-list` component contains the view and controller that use `book` component to show a list of books. The `book` component handle the view and controller of each and every book.
    * `categories` component handle the view and controller to show a list of `categories`. And contains:
      * `category-header` component handling the view and controller for the adding content stip.
    * `shared` directory contains the `book` and `category` `model`s and `service`s.
  * `shared` directory contains the `Nav` component and the `authentication` service that handle all the auth from the server.
  * `Wishlist` component contains the wishlist view, service, and model.

