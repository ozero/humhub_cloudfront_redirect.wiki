
## Put extra js on themes

JS to add `&filename=` on `href` attribute, for passing original filename into CloudFront functions below

- Example [views_layouts/head.php](https://github.com/ozero/humhub_cloudfront_redirect/blob/main/views_layouts/head.php)
- Place the code in your theme, `views/layouts/head.php`


## add extra response header

CloudFront functions to add `content-disposition` response header from query string above.

- Example: [filename-viewer-response.js](https://github.com/ozero/humhub_cloudfront_redirect/blob/main/cloudfront_functions/filename-viewer-response.js)
- Associate this function for `Viewer response` on behavior of your distribution

CloudFront functions to add `chache-control` response header for static contents

- Example: [cachecontrol-viewer-response.js](https://github.com/ozero/humhub_cloudfront_redirect/blob/main/cloudfront_functions/cachecontrol-viewer-response.js)
- Associate this function for `Viewer response` on behavior of your distribution


