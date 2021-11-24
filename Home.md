
# Equip unlimited storage & bandwidth with Humhub instance

Using AWS S3 & Cloudfront, fuse & s3fs, Nginx.

...without modifying Humhub (almost) !

## Overview:

### Get unlimited storage:

- Mounting S3 Using s3fs
  - mkdir `/path/to/mountpoint`, then mount `MY-S3-BUCKET:/YOUR-BUCKET-PATH` on it
  - Example: [fstab.txt](https://github.com/ozero/humhub_cloudfront_redirect/blob/main/etc_fstab/fstab.txt)
- Use s3fs on `/path/to/humhub/uploads`
  - backup your original `uploads`
    - `cp -R /path/to/humhub/uploads /path/to/humhub/uploads_bak`
  - mkdir on s3
    - `aws s3api put-object --bucket MY-S3-BUCKET --key "YOUR-BUCKET-PATH/uploads"`
    - then s3 sync it into `/path/to/mountpoint/uploads`
  - then swap them
    - `mv /path/to/humhub/uploads /path/to/humhub/uploads_bak`
    - `ln -s /path/to/mountpoint/uploads /path/to/humhub/uploads`
  - copy `upload_bak/*` into s3fs moutnpoint
    - `cp -R /path/to/humhub/uploads_bak/* /path/to/humhub/uploads`
- Your access goes through Symlink `/path/to/humhub/uploads` -> mountpoint `/path/to/mountpoint/uploads` -(s3fs)-> s3

### Get unlimited bandwidth (with security):

- Use s3fs on `/path/to/humhub/assets`, `/path/to/humhub/static`
  - backup your original `uploads`
    - `cp -R /path/to/humhub/assets /path/to/humhub/assets_bak`
  - mkdir on s3
    - `aws s3api put-object --bucket MY-S3-BUCKET --key "YOUR-BUCKET-PATH/assets"`
    - then s3 sync it into `/path/to/mountpoint/assets`
  - then swap them
    - `mv /path/to/humhub/assets /path/to/humhub/assets_bak`
    - `ln -s /path/to/mountpoint/assets /path/to/humhub/assets`
  - copy `upload_bak/*` into s3fs moutnpoint
    - `cp -R /path/to/humhub/assets_bak/* /path/to/humhub/assets`
  - repeat this procedure on `/path/to/humhub/static`
- Use s3fs on `/path/to/humhub/themes`
  - backup your original, mkdir on s3.
  - JUST COPY them, do not swap. 
    - `cp -R /path/to/humhub/themes/* /path/to/mountpoint/themes`
  - REMOVE php files in theme.
    - `rm -f /path/to/mountpoint/themes/*/views/layouts/*.php`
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

