
Build the ***Docker Image*** without using ***cached*** versions of previous image build stages.

```bash
sudo docker build \
    -f php-7-2-fpm.Dockerfile \
    --target build-php-7-2-fpm \
    --build-arg APP_ENV=local \
    --build-arg NPM_VERSION=7.24.2 \
    --no-cache \
    -t php-7-2-fpm:latest \
    .
```

**N.B.**

- Using `-f php-7-2-fpm.Dockerfile`

    To specify the *filename* to ***build*** otherwise it is expected to be named `Dockerfile`.

- Using `--target build-php-7-2-fpm`

    To select the ***build target stage*** from the *Dockerfile*, used mostly in ***Multi Stage*** image builds.
    
- Using `--build-arg ARG=value`

    To set build argument values to use.
