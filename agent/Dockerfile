FROM jenkins/inbound-agent:3396.ve02b_5cde31b_2-4-alpine3.24-jdk25

USER root
COPY --from=docker:cli /usr/local/bin/docker /usr/local/bin/docker
USER jenkins