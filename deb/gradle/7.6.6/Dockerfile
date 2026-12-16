###############################################
# Stage 1 — Builder
###############################################
FROM debian:trixie-slim AS builder

ENV LANG=C.UTF-8
ENV JAVA_HOME=/opt/java/openjdk
ENV PATH="${JAVA_HOME}/bin:${PATH}"

# Temurin repo + version
ENV TEMURIN_REPO=adoptium/temurin17-binaries
ENV TEMURIN_TAG=jdk-17.0.20.1%2B1
ENV TEMURIN_VERSION=17.0.20.1_1
ENV TEMURIN_MAJOR=OpenJDK17U
ENV TEMURIN_TYPE=jdk

RUN apt-get update && \
    apt-get install -y --no-install-recommends \
        ca-certificates \
        ca-certificates-java \
        curl \
        wget \
        jq \
        tar \
        unzip \
        bash \
        openssl \
        tzdata \
        fontconfig \
        fonts-noto-core \
        libsecret-1-0 \
        libsecret-1-dev \
        libxml2 \
        libgsf-1-114 \
        p11-kit \
        git \
        git-lfs \
        mercurial \
        subversion \
        bzr && \
    update-ca-certificates && \
    rm -rf /var/lib/apt/lists/*

#################################################
# Download Temurin JDK
#################################################
RUN set -eux; \
    ARCH="$(dpkg --print-architecture)"; \
    case "${ARCH}" in \
        amd64) ASSET_SUFFIX="x64_linux_hotspot" ;; \
        arm64) ASSET_SUFFIX="aarch64_linux_hotspot" ;; \
        *) echo "Unsupported arch: ${ARCH}"; exit 1 ;; \
    esac; \
    API_URL="https://api.github.com/repos/${TEMURIN_REPO}/releases/tags/${TEMURIN_TAG}"; \
    curl -sL --fail --retry 5 --retry-delay 2 \
        -H "User-Agent: docker-build" \
        "$API_URL" \
        -o /tmp/release.json; \
    jq -e '.assets' /tmp/release.json >/dev/null; \
    ASSET_NAME="${TEMURIN_MAJOR}-${TEMURIN_TYPE}_${ASSET_SUFFIX}_${TEMURIN_VERSION}.tar.gz"; \
    SHA_NAME="${ASSET_NAME}.sha256.txt"; \
    ASSET_URL=$(jq -r --arg A "$ASSET_NAME" '.assets[] | select(.name==$A) | .browser_download_url' /tmp/release.json); \
    SHA_URL=$(jq -r --arg A "$SHA_NAME" '.assets[] | select(.name==$A) | .browser_download_url' /tmp/release.json); \
    curl -sL --fail --retry 5 --retry-delay 2 \
        -H "User-Agent: docker-build" \
        "$ASSET_URL" \
        -o /tmp/openjdk.tar.gz; \
    curl -sL --fail --retry 5 --retry-delay 2 \
        -H "User-Agent: docker-build" \
        "$SHA_URL" \
        -o /tmp/openjdk.sha256.raw; \
    CHECKSUM=$(cut -d ' ' -f1 /tmp/openjdk.sha256.raw); \
    echo "${CHECKSUM}  /tmp/openjdk.tar.gz" > /tmp/openjdk.sha256.txt; \
    sha256sum -c /tmp/openjdk.sha256.txt; \
    mkdir -p "$JAVA_HOME"; \
    tar -xzf /tmp/openjdk.tar.gz \
        -C "$JAVA_HOME" \
        --strip-components=1; \
    rm -f /tmp/openjdk*

#################################################
# Copy required shared libraries
#################################################
RUN mkdir -p /opt/libs && \
    cp -a /usr/lib/x86_64-linux-gnu/libfontconfig.so* /opt/libs/ && \
    cp -a /usr/lib/x86_64-linux-gnu/libfreetype.so* /opt/libs/ && \
    cp -a /usr/lib/x86_64-linux-gnu/libxml2.so* /opt/libs/ && \
    cp -a /usr/lib/x86_64-linux-gnu/libsecret-1.so* /opt/libs/ && \
    cp -a /usr/lib/x86_64-linux-gnu/libgsf-1.so* /opt/libs/ && \
    cp -a /usr/lib/x86_64-linux-gnu/libp11-kit.so* /opt/libs/ && \
    cp -a /usr/lib/x86_64-linux-gnu/libcurl.so* /opt/libs/ && \
    cp -a /usr/lib/x86_64-linux-gnu/libssl.so* /opt/libs/ && \
    cp -a /usr/lib/x86_64-linux-gnu/libcrypto.so* /opt/libs/

#################################################
# Install Gradle
#################################################
ENV GRADLE_HOME=/opt/gradle
ENV GRADLE_VERSION=7.6.6

ARG GRADLE_DOWNLOAD_SHA256=673d9776f303bc7048fc3329d232d6ebf1051b07893bd9d11616fad9a8673be0

RUN wget -q \
    "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip" \
    -O /tmp/gradle.zip && \
    echo "${GRADLE_DOWNLOAD_SHA256}  /tmp/gradle.zip" | sha256sum -c - && \
    unzip -q /tmp/gradle.zip -d /opt && \
    mv /opt/gradle-${GRADLE_VERSION} ${GRADLE_HOME} && \
    rm -f /tmp/gradle.zip

#################################################
# Stage 2 — Runtime
#################################################
FROM debian:trixie-slim

ENV LANG=C.UTF-8

ENV JAVA_HOME=/opt/java/openjdk
ENV GRADLE_HOME=/opt/gradle
ENV LD_LIBRARY_PATH=/opt/libs

ENV PATH="${GRADLE_HOME}/bin:${JAVA_HOME}/bin:${PATH}"

RUN apt-get update && \
    apt-get install -y --no-install-recommends \
        ca-certificates \
        ca-certificates-java \
        tzdata \
        bash \
        openssl fontconfig fonts-noto-core && \
    update-ca-certificates && \
    rm -rf /var/lib/apt/lists/*

#################################################
# Copy JDK / Gradle / Libraries
#################################################
COPY --from=builder /opt/java/openjdk /opt/java/openjdk
COPY --from=builder /opt/gradle /opt/gradle
COPY --from=builder /opt/libs /opt/libs

#################################################
# Application User
#################################################
ENV USER_ID=1010
ENV USER_NAME=appuser

RUN useradd -m -u ${USER_ID} -s /bin/bash ${USER_NAME}

#################################################
# Gradle User
#################################################
RUN groupadd --system --gid 1020 gradle && \
    useradd --system \
        --gid gradle \
        --uid 1020 \
        --shell /bin/bash \
        --create-home gradle && \
    mkdir -p /home/gradle/.gradle && \
    chown -R gradle:gradle /home/gradle && \
    chmod -R 777 /home/gradle && \
    ln -s /home/gradle/.gradle /root/.gradle

VOLUME ["/home/gradle/.gradle"]

WORKDIR /home/gradle

COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh

#################################################
# Validate installation
#################################################
RUN java -version && \
    gradle --version

USER 1010

ENTRYPOINT ["/__cacert_entrypoint.sh"]