FROM mcr.microsoft.com/devcontainers/python:3.10

ARG http_proxy
ARG https_proxy
ARG no_proxy

# Configure apt proxy if http_proxy is set
RUN if [ -n "${http_proxy}" ]; then \
      printf 'Acquire::http::Proxy "%s";\nAcquire::https::Proxy "%s";\n' \
        "${http_proxy}" "${https_proxy:-${http_proxy}}" \
        > /etc/apt/apt.conf.d/99proxy; \
    fi

# Inject custom CA certificate before features are installed
COPY ca/ /usr/local/share/ca-certificates/
RUN update-ca-certificates
# Python request module
ENV REQUESTS_CA_BUNDLE=/etc/ssl/certs/ca-certificates.crt
# PIP
ENV PIP_CERT=/etc/ssl/certs/ca-certificates.crt
# Curl
ENV CURL_CA_BUNDLE=/etc/ssl/certs/ca-certificates.crt
# OpenSSL
ENV SSL_CERT_FILE=/etc/ssl/certs/ca-certificates.crt
# Nodejs
ENV NODE_USE_SYSTEM_CA=1
ENV NODE_USE_ENV_PROXY=1

RUN pip3 install --upgrade pip
