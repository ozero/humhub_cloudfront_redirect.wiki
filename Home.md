
# Equip unlimited storage & bandwidth with Humhub instance

Using AWS S3 & Cloudfront, fuse & s3fs, Nginx.

...without modifying Humhub (almost) !

## Overview:

### Get unlimited storage:

- Mounting S3 Using s3fs
  - Example: [fstab.txt](https://github.com/ozero/humhub_cloudfront_redirect/blob/main/etc_fstab/fstab.txt)
- Use s3fs on `/path/to/humhub/uploads`
  - backup your original `uploads` , then swap it using `ln -s /path/to/mountpoint /path/to/humhub/uploads`

### Get unlimited bandwidth (with security):

- Redirect access for uploaded files on Humhub, using Nginx rewrite
  - Example: [nginx_humhub.conf](https://github.com/ozero/humhub_cloudfront_redirect/blob/main/etc_nginx_conf/nginx_humhub.conf)
  - Assume your Humhub using (Pretty URLs)[https://docs.humhub.org/docs/admin/installation/#pretty-urls]
- Write redirector that checks your `$_SESSSION` & privileges, then redirects with signed-url
  - Example: [r.php](https://github.com/ozero/humhub_cloudfront_redirect/blob/main/r.php)
  - Place `r.php` on same directory with `/path/to/humhub/index.php`
  - (I'll write about inside of `r.php`... )

### Less pain on file download.

- JS to add `&filename=` on `href` attribute, for passing original filename into CloudFront functions
  - Example [views_layouts/head.php](https://github.com/ozero/humhub_cloudfront_redirect/blob/main/views_layouts/head.php)
  - Place the code in your theme, `views/layouts/head.php`
- CloudFront functions to add `content-disposition` response header from query string
  - Example: [filename-viewer-response.js](https://github.com/ozero/humhub_cloudfront_redirect/blob/main/cloudfront_functions/filename-viewer-response.js)
  - Associate this function for `Viewer response` on behavior of your distribution


Earlier experiments: https://gist.github.com/ozero/beb89fc6a462320dc60de3ff64006c9d

