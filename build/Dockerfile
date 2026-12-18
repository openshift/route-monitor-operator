FROM quay.io/redhat-services-prod/openshift/boilerplate:latest@sha256:6515da775068674b8f7aa901eb24c6fe7eb47d211b6aff445a81cae5e9434409 AS builder

WORKDIR /workspace
# Copy the Go Modules manifests
COPY go.mod go.mod
COPY go.sum go.sum
# Copy the go source
COPY . .

# Build
# RUN CGO_ENABLED=0 GOOS=linux GOARCH=amd64 GO111MODULE=on go build -mod vendor -o manager main.go
RUN make go-build

# Use distroless as minimal base image to package the manager binary
# Refer to https://github.com/GoogleContainerTools/distroless for more details
FROM registry.access.redhat.com/ubi9/ubi-minimal:9.9-1797496055@sha256:47b58c9be571650bbf7007cd1a8249889cf72c0bfc2b01e62256284911d9d986
WORKDIR /
COPY --from=builder /workspace/build/_output/bin/* /manager
USER nonroot:nonroot

ENTRYPOINT ["/manager"]
