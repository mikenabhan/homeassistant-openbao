# First-party sources only: the official OpenBao image and Home Assistant's base image.
ARG BUILD_FROM

FROM openbao/openbao:2.7.4 AS openbao

FROM ${BUILD_FROM}

COPY --from=openbao /usr/bin/bao /usr/local/bin/bao
COPY rootfs /
RUN chmod a+x /etc/services.d/openbao/run /etc/services.d/openbao/finish

LABEL io.hass.type="addon"
