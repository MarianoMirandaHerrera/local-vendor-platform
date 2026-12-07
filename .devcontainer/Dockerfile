FROM mcr.microsoft.com/devcontainers/base:ubuntu26.04

RUN apt-get update && apt-get install -y \
    openjdk-25-jdk \
    maven \
    curl 

RUN curl -fsSL https://deb.nodesource.com/setup_26.x | bash - && \
    apt-get install -y nodejs