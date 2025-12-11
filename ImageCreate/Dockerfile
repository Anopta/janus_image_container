# Base image
FROM ubuntu:22.04

# Set the Janus version as a build-time variable
ARG JANUS_VERSION=v1.3.2
ENV JANUS_VERSION=${JANUS_VERSION}

ENV DEBIAN_FRONTEND=noninteractive

# Install dependencies
RUN apt-get update && apt-get install -y \
    build-essential libmicrohttpd-dev libjansson-dev libssl-dev libsofia-sip-ua-dev \
    libglib2.0-dev libopus-dev libogg-dev libcurl4-openssl-dev liblua5.3-dev libconfig-dev \
    pkg-config wget git ca-certificates libavutil-dev libavcodec-dev libavformat-dev \
    gengetopt libtool automake autoconf cmake meson ninja-build zlib1g-dev flex bison \
    libwebsockets-dev nano unzip libpsl-dev python3 make g++ curl netcat apache2 \
    apache2-utils ssl-cert && \
    apt-get clean

# Enable Apache modules
RUN a2enmod ssl proxy proxy_http proxy_wstunnel rewrite

# Install curl from source
RUN cd /opt && \
    wget https://github.com/curl/curl/archive/refs/heads/master.zip && \
    unzip master.zip && \
    cd curl-master && \
    ./buildconf && ./configure --with-ssl && make && make install && ldconfig

# Install libsrtp
RUN cd /opt && \
    wget https://github.com/cisco/libsrtp/archive/refs/tags/v2.4.2.tar.gz && \
    tar -xzvf v2.4.2.tar.gz && \
    cd libsrtp-2.4.2 && \
    ./configure --enable-openssl && make && make install

# Install libnice
RUN git clone https://gitlab.freedesktop.org/libnice/libnice.git /opt/libnice && \
    cd /opt/libnice && meson build && ninja -C build && ninja -C build install

RUN echo "/usr/local/lib" >> /etc/ld.so.conf.d/local.conf && ldconfig

# Build Janus Gateway
# Clone and checkout the specified version of Janus
RUN git clone --depth 1 --branch ${JANUS_VERSION} https://github.com/meetecho/janus-gateway.git /opt/janus && \
    cd /opt/janus && \
    sh autogen.sh && \
    ./configure --prefix=/opt/janus --disable-docs --enable-websockets && \
    make && \
    make install && \
    make configs && \
    rm -rf /opt/janus/share/janus/demos && \
    mkdir -p /opt/janus/share/janus/demos && \
    cp -r /opt/janus/share/janus/html/* /opt/janus/share/janus/demos/

# Create certs directory and copy the cert.pem and key.pem files from the build context
RUN mkdir /opt/janus/certs
COPY cert.pem /opt/janus/certs/cert.pem
COPY key.pem /opt/janus/certs/key.pem

# Add the STUN server configuration
RUN sed -i '/nat:/a\\        stun_server = "stun.l.google.com";\n        stun_port = 19302;' /opt/janus/etc/janus/janus.jcfg

# Expose ports for Janus and WebSockets
EXPOSE 8088 8089 8188 8989 8189
EXPOSE 10000-12000/udp

# Set default command to run Janus
CMD ["/opt/janus/bin/janus"]
