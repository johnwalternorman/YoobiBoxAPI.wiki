# YoobiBoxAPI
***

This RESTful API will serve as the back-end Data Tier for a product/review application. It will run on AWS and once completed will only allow access from explicitly listed front-end web applications.  When a mobile front end is added, SSO will be added to authenticate requests with a token created by another API setup specifically for Authentication.

**The planned methods at this point will be the following:**

* GetReviews(Search Term) (Get)
  ->Search Results Object 

* GetReview(productID) (Get)
  ->product review object

* CreateProduct(prodcut object) (PUT)
   ->product object

* CreateReview(productID, review object)(PUT)
   ->review object

* UpdateProduct(prodcut object) (Post)
   ->product object 

* CreateReview(productID, review object) (Post)
   ->review object



