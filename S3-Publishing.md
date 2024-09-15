It's possible not only to expose service from your cluster via Ingress, but also to export static website to S3 bucket.

You may use one of those features, or both of them at once.

One need to provide:

1. Credentials for S3 bucket with kubernetes Secret, e.g.:

    ```
    kind: Secret
    metadata:
      name: s3-publish-credentials
      namespace: your-pagetron-namespace
    
    type: Opaque
    data:
      AWS_ACCESS_KEY_ID: ""
      AWS_SECRET_ACCESS_KEY: ""
      AWS_DEFAULT_REGION: ""
      AWS_ENDPOINT_URL_S3: ""
    ```

2. Enable S3 publishing with `values.yaml`:

    ```
    publicAccess:
      s3:
        enabled: true
    
        secretName: s3-publish-credentials
        bucketName: your-bucket-name
    ```

3. Check the scedule

    ```
    publisher:
      schedule: "*/15 * * * *"
    ```

Also, your S3 bucket supposed to be set up for website hosting:

- AWS: https://docs.aws.amazon.com/AmazonS3/latest/userguide/WebsiteHosting.html
- Yandex Cloud: https://yandex.cloud/en-ru/docs/tutorials/web/static/

Then, you may wait for first Job run and visit your static website, here's a demo one:

https://pagetron-status-page.website.yandexcloud.net