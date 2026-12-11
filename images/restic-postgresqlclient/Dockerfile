# Get the latest restic container to extract the binary from
FROM restic/restic:0.20.0@sha256:93999df80d4ac6cb148e82d2ef1fe6a81996f17ff535e772723538211b31555a as restic

# Get the latest postgres alpine image to support the latest postgres server version
FROM postgres:19.0-alpine@sha256:5ff02674c0b20dbb699e58729e56619dec69c9f3f691f303b629c0326f552c89
COPY --from=restic /usr/bin/restic /usr/bin

ENTRYPOINT ["/usr/bin/restic"]
