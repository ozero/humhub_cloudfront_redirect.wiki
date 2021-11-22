I'll write here about

- Mounting S3 Using s3fs
- Use s3fs on `/path/to/Humhub/uploads`
- Setup Cloudfront & signed URL
- Redirect access for uploaded files on Humhub, using Nginx rewrite
  - Example: [nginx_humhub.conf](https://github.com/ozero/humhub_cloudfront_redirect/blob/main/nginx_conf/nginx_humhub.conf)
- Write redirector that checks your session & privileges, then redirects with signed-url
  - Example: [r.php](https://github.com/ozero/humhub_cloudfront_redirect/blob/main/r.php)
  - Place `r.php` on same directory with `/path/to/humhub/index.php`
- JS to add `&filename=` on `href` attribute, for passing original filename into CloudFront functions
  - Example [views_layouts/head.php](https://github.com/ozero/humhub_cloudfront_redirect/blob/main/views_layouts/head.php)
- CloudFront functions to add `content-disposition` response header from query string
  - Example: [filename-viewer-response.js](https://github.com/ozero/humhub_cloudfront_redirect/blob/main/cloudfront_functions/filename-viewer-response.js)
  - Associate this function for `Viewer response` on behavior of your distribution

Earlier experiments: https://gist.github.com/ozero/beb89fc6a462320dc60de3ff64006c9d

