FROM quay.io/redhat-services-prod/openshift/boilerplate:latest@sha256:83f74feb9efb636178f84f362e3bb528eea7a7f8bdd8978b797f6af66f8d8378 AS builder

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
FROM registry.access.redhat.com/ubi9/ubi-minimal:9.9-1796838022@sha256:597d58634e145d840c1508f8c4997e4b3e3a946447f50ab45324ebfcc4769e69
WORKDIR /
COPY --from=builder /workspace/build/_output/bin/* /manager
USER nonroot:nonroot

ENTRYPOINT ["/manager"]
