My notes on developing changes to compiler-explorer

`git clone https://github.com/mattgodbolt/compiler-explorer` (or this)

`git clone https://github.com/compiler-explorer/infra`

`git clone https://github.com/mattgodbolt/compiler-explorer-image`

`git clone https://github.com/madduci/docker-compiler-explorer`

Patch a docker image, using some of the stuff from docker-compiler-explorer:

`diff --git a/clang/Dockerfile b/clang/Dockerfile
index 7f0a7f6..6984b56 100644
--- a/clang/Dockerfile
+++ b/clang/Dockerfile
@@ -18,12 +18,23 @@ RUN apt update -y -q && apt upgrade -y -q && apt update -y -q && \
     make \
     patch \
     python \
+    python3.8 \
+    python3.8-venv \
+    python3-wheel \
     s3cmd \
     subversion \
     texinfo \
     wget \
     xz-utils \
-    zlib1g-dev
+    zlib1g-dev && \
+    curl -sL https://deb.nodesource.com/setup_12.x | bash - \
+    && apt-get install -y \
+        ca-certificates \
+        nodejs \
+    && apt-get autoremove --purge -y \
+    && apt-get autoclean -y \
+    && rm -rf /var/cache/apt/* /tmp/* \
+    && npm i @sentry/node

 RUN mkdir -p /root
 COPY build /root/`
`docker build -t ce:v1 compiler-explorer-image/clang`
