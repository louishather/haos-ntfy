# Pin an exact tag, never `latest`. Bumping it also bumps `version` in config.yaml
# and adds a CHANGELOG.md entry (see docs/release.md).
FROM binwiederhier/ntfy:v2.38.4

COPY server.yml /etc/ntfy/server.yml
COPY run.sh /run.sh
RUN chmod 755 /run.sh

ENTRYPOINT ["/run.sh"]
