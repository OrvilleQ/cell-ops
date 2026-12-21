FROM debian:trixie-slim@sha256:faa19aad47c2bab02ff384beff2e98af8a452d6a089015a639b502e123d48979
RUN apt-get update \
    && DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends \
       postfix libsasl2-modules libsasl2-modules-db sasl2-bin ca-certificates \
    && rm -rf /var/lib/apt/lists/*
COPY main.cf /etc/postfix/main.cf
COPY smtpd.conf /etc/postfix/sasl/smtpd.conf
COPY --chmod=0755 entrypoint.sh /usr/local/bin/postfix-relay
# smtpd must be able to read the SASL database outside the queue chroot.
RUN postconf -F smtp/inet/chroot=n
EXPOSE 25
ENTRYPOINT ["/usr/local/bin/postfix-relay"]
