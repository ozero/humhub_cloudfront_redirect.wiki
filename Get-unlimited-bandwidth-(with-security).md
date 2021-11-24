Let's offload the static bandwidth to Cloudfront.

### Secure your contents even they are on CDN

I decided to use signed-url.

- https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-signed-urls.html

### Use s3fs on assets & static

- backup your original `assets`
  - `cp -R /path/to/humhub/assets /path/to/humhub/assets_bak`
- mkdir on s3
  - `aws s3api put-object --bucket MY-S3-BUCKET --key "YOUR-BUCKET-PATH/assets"`
  - then s3 sync it into `/path/to/mountpoint/assets`
- then swap them
  - `mv /path/to/humhub/assets /path/to/humhub/assets_bak`
  - `ln -s /path/to/mountpoint/assets /path/to/humhub/assets`
- copy `upload_bak/*` into s3fs moutnpoint
  - `cp -R /path/to/humhub/assets_bak/* /path/to/humhub/assets`

repeat this procedure on `/path/to/humhub/static`


### Use s3fs on themes

- backup your original, mkdir on s3.
- JUST COPY them into `mountpoint`, do not swap. 
  - `cp -R /path/to/humhub/themes/* /path/to/mountpoint/themes`
- REMOVE php files in theme.
  - `rm -f /path/to/mountpoint/themes/*/views/layouts/*.php`


### Redirect access for uploaded files on Humhub, using Nginx rewrite

I decided not to customize Humhub. And using Nginx rewrite to wrap its behavior.

- Nginx parse your request and call the redirector below, using rewrite.
- Example: [nginx_humhub.conf](https://github.com/ozero/humhub_cloudfront_redirect/blob/main/etc_nginx_conf/nginx_humhub.conf)
- Assume your Humhub using [Pretty URLs](https://docs.humhub.org/docs/admin/installation/#pretty-urls)


### Secure `/uploads/files/*` on Cloudfront

Assume you've created the Cloudfront distribution of your s3 bucket & done Alternate-domain-names setting, CORS related setting.

Set up your public & private key pair

- Create your key pair with `openssh`

Open Cloudfront and secure `/uploads/files/*` on your distribution with `Behaviors` setting

- Set up keys on `Key management: Public keys`
- On the distribution, open tab `Behaviors`, then create Behavior
  - Set Path pattern as `/uploads/file/*`
  - Allow `GET, HEAD, OPTIONS` header (Allows CORS preflight)
  - `Restrict viewer access` with `Yes`, `Trusted key groups (recommended)`
  - Specify the public key you've uploaded.

Then all access to `/uploads/file/*` are required the signed-url.

### Write redirector that checks your `$_SESSSION` & privileges, then redirects with signed-url

This redirector parse `$_GET` param from Nginx, then generate signed (& short-living) url, then forward.

- Example: [r.php](https://github.com/ozero/humhub_cloudfront_redirect/blob/main/r.php)
- Place private key on your humhub server. Redirector uses the key to sign.
- Place `r.php` on same directory with `/path/to/humhub/index.php`
- Add setting `params=>cdn_redirect=>[]` on `/path/to/humhub/protected/config/common.php`
  - Example is written inside of `r.php`
- (I'll write about inside of `r.php`... )


### Conclusion

- Your access to `assets`, `static`, `themes` are offloaded to CDN.
- Your access to `uploads` are offloaded to CDN, secured by signed-url.
- But when you download files from `upload`, its filename is always `file`.

Next: [[Less pain on file download|Less-pain-on-file-download]]


