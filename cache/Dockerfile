
FROM alpine:3.24

WORKDIR /usr/src/app

COPY populate .
COPY install-dotnet .
COPY healthcheck .
copy nuget.config .

SHELL ["/bin/ash", "-o", "pipefail", "-c"]

RUN apk add --no-cache \
        bash=~5.3 \
        ca-certificates=~20261020 \
        curl=~8.23 \
        doas=~6.8 \
        git=~2.54 \
        gnupg=~2.4 \
        icu-libs=~78.1 \
        jq=~1.8 \
        krb5-libs=~1.22 \
        libgcc=~15.2 \
        libintl=~1.0 \
        libssl3=~3.5 \
        libstdc++=~15.2 \
        openssh=~10.3 \
        sed=~4.9 \
        zlib=~1.3

# Add Updater group
RUN \
    # Add updater user \
    mkdir /local && \
    addgroup -S "updater" && \
    adduser -S -D "updater" -G "updater" -u 998 -h /local && \
    chmod -R 700 /local && \
    echo 'permit nopass :updater as root' > /etc/doas.d/doas.conf && \
    ls -la /usr/src/app/ && \
    mkdir -p /local/.nuget/NuGet && \
    cp /usr/src/app/nuget.config /local/.nuget/NuGet/NuGet.Config && \
    chown -R updater:updater /local && \
    mkdir -p /root/.nuget/NuGet && \
    cp /usr/src/app/nuget.config /root/.nuget/NuGet/NuGet.Config

USER 998

RUN \
    mkdir -p /local/dotnet && \
    mkdir -p /local/downloads

ENTRYPOINT [ "/usr/src/app/populate" ]

ENV DOTNET_CHANNELS="$DOTNET_CHANNELS"
ENV REPOS_LIST="$REPOS_LIST"
ENV PACKAGES="$PACKAGES"
ENV TEMPLATE="$TEMPLATE"
ENV RELEASE="$$RELEASE"

HEALTHCHECK --interval=5s --timeout=2s --retries=3 --start-period=60s CMD [ "/usr/src/app/healthcheck" ]
