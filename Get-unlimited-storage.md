
Let's offload storage usage to s3.

### Mounting S3 Using s3fs

- mkdir `/path/to/mountpoint`, then mount `MY-S3-BUCKET:/YOUR-BUCKET-PATH` on it
- Example: [fstab.txt](https://github.com/ozero/humhub_cloudfront_redirect/blob/main/etc_fstab/fstab.txt)

### Use s3fs on `/path/to/humhub/uploads`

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

### Conclusion

Your access goes through Symlink `/path/to/humhub/uploads` -> mountpoint `/path/to/mountpoint/uploads` -(s3fs)-> s3

...And, your traffic caused by `/path/to/humhub/uploads` still consumes bandwidth of your hosting.

Let's move them on CDN.

Next: [[Get unlimited bandwidth (with security)|Get-unlimited-bandwidth-(with-security)]]

