FROM quay.io/redhat-services-prod/openshift/boilerplate:latest@sha256:1a03a791f5ee61f24d89a6140bf372f11c28c1f33cbf1ed2798467671e9e62f5 AS builder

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
FROM registry.access.redhat.com/ubi9/ubi-minimal:9.9-1797412463@sha256:cdad2bb34938366adda32bf0577b401825b78c0f07bcf2bbd3242b684320a5eb
WORKDIR /
COPY --from=builder /workspace/build/_output/bin/* /manager
USER nonroot:nonroot

ENTRYPOINT ["/manager"]
