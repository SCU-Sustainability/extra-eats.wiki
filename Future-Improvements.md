* Scroll to reload the feed
* Direct to CDN image upload.

See if Cloudinary has direct to CDN client SDK feature. If not, look into other services like AWS S3, which definitely does. You'll want to send all the post information in an initial request. The server will hold the post in memory with an expiration, and the client with send a request after uploading the image which will send the image URL to the server. Once the server receives the image URL, it will store the post entirely into mongoose.