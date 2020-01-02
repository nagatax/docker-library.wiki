## Environment variables for building and testing

docker hub内で使用できる環境変数の値を表示する。

- SOURCE_BRANCH  
  the name of the branch or the tag that is currently being tested.  
  ex) `gcc-develop`

- SOURCE_COMMIT  
  the SHA1 hash of the commit being tested.  
  ex) `4fb713dgag8aewaf20fgee3ea6e0932babb05d644`

- COMMIT_MSG  
  the message from the commit being tested and built.  
  ex) `環境変数の表示`  

- DOCKER_REPO  
  the name of the Docker repository being built.  
  ex) `index.docker.io/nagatax/gcc`

- DOCKERFILE_PATH  
  the dockerfile currently being built.  
  ex) `Dockerfile`

- CACHE_TAG  
  the Docker repository tag being built.  
  ex) `develop`

- IMAGE_NAME  
  the name and tag of the Docker repository being built.  
  (This variable is a combination of DOCKER_REPO:CACHE_TAG.)  
  ex) `index.docker.io/nagatax/gcc:develop`

## Advanced options for Autobuild and Autotest

[Advanced options for Autobuild and Autotest](https://docs.docker.com/docker-hub/builds/advanced/)

## Execute the circleci on local machine

```bash
circleci local execute --job "job name" \
    -e DOCKER_USER="User name of DockerHub" \
    -e DOCKER_PASS="Password of DockerHub"
```

## Enable BuildKit

```bash
export DOCKER_BUILDKIT=1
```

## Build a docker image on circleci

circleciでDockerイメージを作成する場合、.circleci/config.yml内に`setup_remote_docker`ステップを追加します。  
詳細は[こちら](https://circleci.com/docs/ja/2.0/building-docker-images/) (circleiのサイトに飛びます)

```yaml
jobs:
  build:
    steps:
      # ... アプリのビルド・テストに関する記述 ...

      - setup_remote_docker
```