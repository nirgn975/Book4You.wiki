#### This table will list all the endpoints and their available CRUD actions:

| **HTTP Method** | **Resource Endpoint** | **Input** | **Success Response** | **Error Response** | **Description** |
|:------:|:------:|:------:|:------:|:------:|:------:|
| GET | `/books` | N/A | Status: 200<br>Body: Books array | Status: 500 | Retrieves all the books |
| POST | `/books/{id}` | New book entity | Status: 200 | Status: 500 | Create new book |
| PUT | `/books/{id}` | The changed values of a book | Status: 200 | Status: 500 | Update book values |
| DELETE | `/books/{id}` | The book id to delete | Status: 200 | Status: 500 | Delete a book |
| --- | --- | --- | --- | --- | --- |
| GET | `/categories` | N/A | Status: 200<br>Body: Categories array | Status: 500 | Retrieves all the categories |
| POST | `/categories/{id}` | New category entity | Status: 200 | Status: 500 | Create new category |
| PUT | `/categories/{id}` | The changed values of a category | Status: 200 | Status: 500 | Update category values |
| DELETE | `/categories/{id}` | The category id to delete | Status: 200 | Status: 500 | Delete a category |
| --- | --- | --- | --- | --- | --- |
| GET | `/users` | N/A | Status: 200 | Status: 500 | Retrieves all the users |
| PATCH | `/users/{userId}/wishList/{bookId}` | The User ID<br>The Book ID | Status: 200 | Status: 500 | Add book to user's wishList |
| DELETE | `/users/{userId}/wishList/{bookId}` | The User ID<br>The Book ID | Status: 200 | Status: 500 | Remove book from user's wishlist |
| GET | `/users/checkUserAdmin/{userId}` | The User ID | Status: 200<br>Body: Boolean string | Status: 500 | Check if user has an Admin permissions |
| GET | `/users/getUserId/{userName}` | The Username | Status: 200<br>Body: User ID | Status: 500 | Get the user ID be the username |
| --- | --- | --- | --- | --- | --- |
| GET | `/carts` | N/A | Status: 200 | Status: 500 | Retrieves all the carts |
| PATCH | `/carts/{cartId}/addToCart/{bookId}` | The Cart ID<br>The Book ID | Status: 200 | Status: 500 | Add new book a cart |
| PATCH | `/carts/{cartId}/removeFromCart/{bookId}` | The Cart ID<br>The Book ID | Status: 200 | Status: 500 | Remove book from a cart |
| DELETE | `/carts/{cartId}` | The Cart it | Status: 200 | Status: 500 | Delete the cart content |
| --- | --- | --- | --- | --- | --- |
| GET | `/orders` | N/A | Status: 200 | Status: 500 | Retrieves all the orders |
| POST | `/orders/addNewOrder` | Body: The order data | Status: 200 | Status: 500 | Add a new order |
| DELETE | `/orders/{id}` | The order id to delete | Status: 200 | Status: 500 | Delete an order |