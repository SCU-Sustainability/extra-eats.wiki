### High Priority

* Email confirmation or SCU single sign on
* Push notifications on iOS
  * Need apple developer account, can use either onesignal (which is currently implemented but not working) or firebase

### Medium Priority

* Stay logged in when app closes
* Password reset

### Lower Priority

* Example greyed-out post when no posts in feed
* Scroll up to reload the feed
* Direct to CDN image upload

See if Cloudinary has direct to CDN client SDK feature. If not, look into other services like AWS S3, which definitely does. You'll want to send all the post information in an initial request. The server will hold the post in memory with an expiration, and the client with send a request after uploading the image which will send the image URL to the server. Once the server receives the image URL, it will store the post entirely into mongoose. The client can also cache posts, and so the image can directly be cached so the post is stored locally immediately.