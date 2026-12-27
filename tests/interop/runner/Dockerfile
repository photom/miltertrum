# The runner builds the interop tests while the build still has network
# access, then runs them offline inside the internal Compose network.
FROM rust:1.100-slim-trixie@sha256:ad7ede69a91f2774ba938f9beeb7971568f056854f269b7be7b27cfb4d72062e
WORKDIR /src
COPY . .
RUN cargo test -p miltertrum-interop --locked --no-run
ENV CARGO_NET_OFFLINE=true
CMD ["cargo", "test", "-p", "miltertrum-interop", "--locked", "--", "--ignored", "--test-threads=1"]
