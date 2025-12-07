FROM mcr.microsoft.com/devcontainers/base:ubuntu

RUN sudo apt-get update && sudo apt-get install -y --no-install-recommends \
    maven \
    openjdk-21-jdk \
    mysql-server \
    && rm -rf /var/lib/apt/lists/*

# Install latest go versiion
RUN sudo wget https://go.dev/dl/go1.22.12.linux-arm64.tar.gz \
    && tar -C /usr/local -xzf go1.22.12.linux-arm64.tar.gz \
    && rm go1.22.12.linux-arm64.tar.gz

# Add go to the PATH
ENV PATH="/usr/local/go/bin:${PATH}"