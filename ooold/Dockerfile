FROM chimeralinux/chimera:latest AS builder

ENV AWK_SHA256SUM="626d7d19f8e4ceae70f60e2e662291789e0f54ab86945317a3d5693c30f847a2"
ENV AWK_VERSION="20251225"
ENV DASH_VERSION="0.5.13.2"
ENV HEIRLOOM_SHA256SUM="8857891f9be332ebc9c6a4be9cc232db5a7022cfb80876635c3c2c2243a667ff"
ENV HEIRLOOM_VERSION="250220"

RUN apk upgrade --interactive=no && \
    apk add --interactive=no --no-cache \
      bash \
      bison \
      bzip2-devel-static \
      chimerautils-extra \
      clang \
      curl \
      flex \
      gmake \
      gtar \
      libatomic-chimera-devel-static \
      libunwind-devel-static \
      linux-headers \
      musl-devel \
      musl-devel-static \
      ncurses-devel-static \
      zlib-ng-compat-devel \
      zlib-ng-compat-devel-static

WORKDIR /build

# build our filesystem hierarchy
RUN mkdir -p /rootfs/bin \
    /rootfs/dev \
    /rootfs/etc \
    /rootfs/lib \
    /rootfs/proc \
    /rootfs/usr/bin \
    /rootfs/usr/share/man \
    /rootfs/usr/share/terminfo/v \
    /rootfs/sys

# build dash
#   - http://gondor.apana.org.au/~herbert/dash
RUN curl -LO http://gondor.apana.org.au/~herbert/dash/files/dash-${DASH_VERSION}.tar.gz && \
    curl -LO http://gondor.apana.org.au/~herbert/dash/files/dash-${DASH_VERSION}.tar.gz.sha512sum && \
    awk '/dash.*.tar.gz/ {print $1, $3}' dash-${DASH_VERSION}.tar.gz.sha512sum | sha512sum -c && \
    gtar zxf dash-${DASH_VERSION}.tar.gz

WORKDIR /build/dash-${DASH_VERSION}

RUN ./configure --prefix=/ && \
    make && \
    make DESTDIR=/rootfs install && \
    mv /rootfs/share/man/man1 /rootfs/usr/share/man && \
    rmdir /rootfs/share/man && \
    rmdir /rootfs/share

WORKDIR /rootfs/bin

RUN ln -s dash sh

# build awk
#   - https://github.com/onetrueawk/awk
WORKDIR /build

RUN curl -LO https://github.com/onetrueawk/awk/archive/refs/tags/${AWK_VERSION}.tar.gz && \
    echo "${AWK_SHA256SUM} ${AWK_VERSION}.tar.gz" | sha256sum -c && \
    gtar zxf ${AWK_VERSION}.tar.gz

WORKDIR /build/awk-${AWK_VERSION}

RUN make && \
    install -m 0755 a.out /rootfs/usr/bin/awk

# build the heirloom ng toolchest (not including awk variants)
#   - https://heirloom-ng.pindorama.net.br
#   - https://heirloom.sourceforge.net - original heirloom toolchest project
WORKDIR /build

RUN curl -LO https://github.com/Projeto-Pindorama/heirloom-ng/releases/download/${HEIRLOOM_VERSION}/heirloom-${HEIRLOOM_VERSION}.tar.bz2 && \
    echo "${HEIRLOOM_SHA256SUM} heirloom-${HEIRLOOM_VERSION}.tar.bz2" | sha256sum -c && \
    gtar jxvf heirloom-${HEIRLOOM_VERSION}.tar.bz2

WORKDIR /build/heirloom-ng-${HEIRLOOM_VERSION}

COPY heirloom-ng-Makefile.mk.patch .
COPY heirloom-ng-date.c.patch .
COPY heirloom-ng-id.c.patch .
COPY heirloom-ng-makefile.patch .
COPY heirloom-ng-mk.config.patch .

RUN patch -p0 < heirloom-ng-date.c.patch && \
    patch -p0 < heirloom-ng-id.c.patch && \
    patch -p0 < heirloom-ng-Makefile.mk.patch && \
    patch -p0 < heirloom-ng-makefile.patch && \
    patch -p0 < heirloom-ng-mk.config.patch && \
    make && \
    make ROOT=/rootfs install

# do some last little bits
WORKDIR /rootfs

RUN echo 'root:*:0:' > ./etc/group && \
    echo 'root:x:0:0:root:/:/bin/sh' > ./etc/passwd && \
    echo 'MANPATH=/usr/share/man:/usr/share/man/5man; export MANPATH' > ./etc/profile && \
    echo 'PATH=/bin:/usr/bin:/usr/5bin:/usr/5bin/posix:/usr/5bin/posix2001:/usr/5bin/s42:/usr/5lib:/usr/5lib/spell:/usr/ccs/bin:/usr/ucb; export PATH' >> ./etc/profile && \
    echo '. /etc/profile' > ./.profile && \
    echo 'PS1="% "; export PS1' >> ./.profile && \
    echo 'TERM=vt220; export TERM' >> ./.profile && \
    chmod 0644 ./.profile \
        ./etc/group \
        ./etc/passwd \
        ./etc/profile && \
    chown 0:0 ./.profile \
        ./etc/group \
        ./etc/passwd \
        ./etc/profile

FROM scratch

COPY --from=builder /rootfs/ /
COPY --from=builder /lib/libc.so /lib/ld-musl-*.so.1 /lib/
COPY --from=builder /usr/share/terminfo/v/vt220 /usr/share/terminfo/v/

ENTRYPOINT ["/bin/sh"]
CMD ["-i", "-l"]
