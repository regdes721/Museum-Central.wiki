## User Authorization/Authentication

### Sign up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
* When I'm on the `/signup` page:
  * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
  * I would like the website to log me in upon successful completion of the sign-up form.
    * So that I can seamlessly access the site's functionality
* When I enter invalid data on the sign-up form:
  * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log in 

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
* When I'm on the `/login` page:
  * I would like to be able to enter my email and password on a clearly laid out form.
  * I would like the website to log me in upon successful completion of the lob-up form.
    * So that I can seamlessly access the site's functionality
* When I enter invalid data on the log-up form:
  * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
* When I'm on either the `/signup` or `/login` pages:
  * I can click on a Demo User button to log me in and allow me access as a normal user.
    * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
* While on any page of the site:
  * I can log out of my account and be redirected to the landing page
    * So that I can easily log out to keep my information secure.

## Museums

### View Museums

* As a logged in user and as a visitor, I want to be able to view all museums the website hosts
* When I'm on the /museums page or after clicking the 'Museums' button located next to the Menu Button:
  * I can view a list of all available museums, including the museum name and preview image
    * So that I can select a museum that I want to learn more about
* When I’m on the /museums/:museumid page:
  * I can view details of the museum I selected, including name, description, contact information, and available products
    * So that I can shop at my favorite museums

### Create Museums

* As a logged in user, I want to be able to create a museum
* When I’m on any page:
  * I expect to click on a “+” button displayed next to the shopping cart icon
  * I expect a pop up menu to come up displaying the option to “Create a Museum”
  * When I click on Create a Museum option, I expect to be brought to a new page (/museums/new) asking for the museum details (name, description, image, store name, store address, phone number, email, and museum website)
    * I would like the website to redirect me to the museum's page upon successful completion of the museum form.
      * So that I can seamlessly access the site's functionality
    * When I enter invalid data on the museum form:
      * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries.
        * So that I can try again without needing to refill forms I entered valid data into.

### Update Museums

* As a logged in user, I want to be able to update a museum I've created
* When I’m on the `/museums/:museumid` page of a museum I've created:
  * I expect to click on an “Edit Museum” button displayed next to the museum name
  * When I click on the Edit Museum option, I expect to be brought to a new page (/museums/:museumid/edit) asking for the museum details (name, description, image, store name, store address, phone number, email, and museum website), with the details filled in with what the database currently has for those fields
    * I would like the website to redirect me to the museum's page upon successful completion of the museum form.
      * So that I can seamlessly access the site's functionality
    * When I enter invalid data on the museum form:
      * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries.
        * So that I can try again without needing to refill forms I entered valid data into.

### Delete Museums

* As a logged in user, I should be able to delete any museum I've created
* When I’m on the `/museums/:museumid` page of a museum I've created:
  * I expect to click on an “Delete Museum” button displayed next to the museum name and underneath the Edit Museum Button
  * When I click on the Delete Museum button, I expect to be shown a modal asking for confirmation that I want the museum to be deleted
    * I would like the website to redirect me to the landing page when selecting Yes on the delete confirmation modal
      * So that I can seamlessly access the site's functionality
    * I would like the modal to close when selecting No on the delete confirmation modal
      * So that I can seamlessly access the site's functionality

## Products

### View Products

* As a logged in user and as a visitor, I expect to see:
  * the website's list of available products sorted by category on the pages that the menu drop down button on the left-hand side has links to
  * the website's best sellers previewed on the landing page, with a Best Sellers Button below that navigates to a more detailed link
  * the website's best sellers page (`/best-sellers`), with links that navigate to a more detailed page about each product
  * a museum's best sellers previewed on the museum details page (`/museums/:museumid`), with a Best Sellers Button below that navigates to a more detailed link
  * a museum's list of products (`/museums/:museumid/products`), with links that navigate to a more detailed page about each product
  * a product details list (`products/:productid/details`)

### Create Products

* As a logged in user, I want to be able to create a product for any museum that I have created
* When I’m on any page:
  * I expect to click on a “+” button displayed next to the shopping cart icon
  * I expect a pop up menu to come up displaying the option to “Create a Product”
  * When I click on Create a Product option, I expect to be brought to a new page (/products/new) asking for the product details (name, description, image(s), price, category, museum, characteristics, and quantity available)
    * I would like the website to redirect me to the product's detail page upon successful completion of the product form.
      * So that I can seamlessly access the site's functionality
    * When I enter invalid data on the product form:
      * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries.
        * So that I can try again without needing to refill forms I entered valid data into.

### Update Products

* As a logged in user, I want to be able to create a product for any product that I have created
* When I’m on the /products/:productid page of a product I created:
  * I expect to click on an “Edit Product” button displayed next to the product name
  * When I click on the Edit Product option, I expect to be brought to a new page (/products/:productid/edit) asking for the product details (name, description, image(s), price, category, museum, characteristics, and quantity available), with the details filled in with what the database currently has for those fields
    * I would like the website to redirect me to the product details page upon successful completion of the product form.
      * So that I can seamlessly access the site's functionality
    * When I enter invalid data on the museum form:
      * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries.
        * So that I can try again without needing to refill forms I entered valid data into.

### Delete Products

* As a logged in user, I should be able to delete any product I've created
* When I’m on the /products/:productid page of a museum I've created:
  * I expect to click on an “Delete Product” button displayed next to the product name and underneath the Edit Product Button
  * When I click on the Delete Product button, I expect to be shown a modal asking for confirmation that I want the product to be deleted
    * I would like the website to redirect me to the landing page when selecting Yes on the delete confirmation modal
      * So that I can seamlessly access the site's functionality
    * I would like the modal to close when selecting No on the delete confirmation modal
      * So that I can seamlessly access the site's functionality

## Carts

### View Carts

* As a logged in user, I want to be able to view my cart
* When I'm on the /cart page or after clicking the Cart button located on the bottom-right corner of the Nav bar (next to the “+” button):
  * I can view a list of all products added to the cart (including the product name, preview image, quantity, price), a drop down menu to update the quantity of each product, a Delete button next to each item, a sum total of all the cart's products, and an Order button
    * So that I can easily manage the total expenses of the cart 

### Create Carts

* As a logged in user, I want to be able to create my cart
* When I'm on the product details page of a product I would like to purchase:
  * I can press the Add Cart Button to create a new cart (if a cart has not already been created) and add that item to the cart (as a quantity of 1)
    * So that I can checkout from the cart once I am finished shopping

### Update Carts

* As a logged in user, I want to be able to update my cart
* When I'm on the /cart page or after clicking the Cart button located on the bottom-right corner of the Nav bar (next to the “♥️” button):
  * I can use a drop down menu to update the quantity of each product in my cart and a Delete button next to each item to delete items from my cart
    * So that I can easily manage the total expenses of the cart and update/remove products in my cart

### Delete Carts

* As a logged in user, I want to be able to delete my cart
* When I'm on the /cart page or after clicking the Cart button located on the bottom-right corner of the Nav bar (next to the “+” button):
  * I can delete the cart by pressing the Order button to complete a transaction using the content of this cart

## Wishlists

### View Wishlists

* As a logged in user, I want to be able to view my wishlist
* When I'm on the /wishlist page or after clicking the Wishlist (♥️) button located on the bottom-right corner of the Nav bar (next to the “+” button):
  * I can view a list of all products added to the wishlist (including the product name, preview image, price), a Delete button next to each item, and an Add to Cart button
    * So that I can create personalized collections of products I want to buy and save them in my user account for future reference

### Create Wishlists

* As a logged in user, I want to be able to create my wishlist
* When I'm on the product details page of a product I would like to purchase:
  * I can press the Add to Wishlist (♥️) Button to create a new wishlist (if a wishlist has not already been created) and add that item to the cart 
    * So that I can create personalized collections of products I want to buy and save them in my user account for future reference

### Update Wishlist

* As a logged in user, I want to be able to update my wishlist
* When I'm on the /wishlist page or after clicking the Wishlist (♥️) button located on the bottom-right corner of the Nav bar (next to the “+” button):
  * I can use a Delete button next to each item to delete items from my cart
    * So that I can easily update/remove products in my wishlist