# BUILD_VERSION is passed in by the Home Assistant build-image action and
# matches the git tag, which is also the tag of the govee binary image.
ARG BUILD_VERSION
FROM ghcr.io/codecraftsmanreact/govee2mqtt:${BUILD_VERSION} AS govee2mqtt

FROM ghcr.io/home-assistant/base:3.23
COPY run.sh /run.sh
COPY --from=govee2mqtt /app/govee /app/
COPY --from=govee2mqtt /app/assets /app/assets/
COPY --from=govee2mqtt /app/AmazonRootCA1.pem /app/
LABEL \
  org.opencontainers.image.title="Home Assistant Add-on: Govee to MQTT Bridge" \
  org.opencontainers.image.description="Acts as a bridge between Govee devices and Home Assistant, via the Home Assistant MQTT Integration." \
  org.opencontainers.image.source="https://github.com/CodeCraftsmanReact/govee2mqtt" \
  org.opencontainers.image.licenses="MIT"
CMD [ "/run.sh" ]
