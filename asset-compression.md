![Compression image](https://www.startpage.com/av/proxy-image?piurl=https%3A%2F%2Fmiro.medium.com%2Fmax%2F1050%2F1%2AmSID8QuKF-c3qOsDO_nbnw.png&sp=1649256978Ta28e0e65b8c50aabe62b3a3ba5cf4adda929aaf7e7f51481ee45e9a9071f78f9)

***

# What is asset compression?
Compression allows you can greatly decrease the size of the response body and hence increase the speed of a web app, this is especially useful on websites with a lot of user traffic. On a large scale it can shave off seconds on loading the web app, however (in our case) on a small scale the difference is less noticeable unless the website in general is very heavy. 

# Compression
I am using the node module called **Compression** to compress the body of our web app, as it is easy to implement and is used by a lot of other developers (over 14M weekly downloads). 

## Usage
Like other node modules we install compression by running `$ npm install compression` in our terminal and require it in our code `const compression = require('compression')` next we enable body compression with the following code:
```javascript
app.use(compression({
    level: 6,
    threshold: 1000
}));
```
With `level` you specify how much compression you want ranging from 0 (no compression) to 9 (best compression), I chose for `level 6` as it's the default and our web app isn't particularly heavy so no aggressive compression is necessary. With `threshold` you specify at what size (in bytes) does compression get enabled, I chose for `1kb` as anything less at the moment isn't worth compression in my opinion. To check if the compression is working you can check network within the inspection of your browser, under **Request headers** the Accept-encoding should show `gzip, deflate.`

# What I couldn't implement
I wanted to be able compress images that are uploaded from the client to the server. So when the user uploads a large high quality image as their profile picture it would compress it to ensure a minimal loading time, however I did not have enough time to research and implement this feature.

# Sources
* [Video about compression](https://www.youtube.com/watch?v=jZ6x5Ab7Bgc)
* [Node module for compression](https://www.npmjs.com/package/compression)












