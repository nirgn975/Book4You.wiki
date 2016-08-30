# Server:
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
  * `Cart` component handle the cart view, service, and model.
  * `Content` component is the main component that contains the `Books` and `Categories` components, services, and models.
  * `shared` directory contains the `Nav` component and the `authentication` service that handle the all the auth from the server.
  * `Wishlist` component

