# StrataStore Container Images

This repository hosts public container images for StrataStore components, built and published to GitHub Container Registry (GHCR).

## 📦 Available Images

All images are available at `ghcr.io/stratafusion-networks/stratastore-images/`:

### Core Components
- **`manager`** - StrataStore Manager component
- **`csi-driver`** - Container Storage Interface driver
- **`operator`** - Kubernetes operator for StrataStore

## 🚀 Usage

### Pull Images
```bash
# Pull latest images
docker pull ghcr.io/stratafusion-networks/stratastore-images/manager:latest
docker pull ghcr.io/stratafusion-networks/stratastore-images/csi-driver:latest
docker pull ghcr.io/stratafusion-networks/stratastore-images/operator:latest

# Pull specific version
docker pull ghcr.io/stratafusion-networks/stratastore-images/manager:v1.0.0
```

## 🏷️ Image Tags

Images are tagged with multiple formats:

- **`latest`** - Latest build from main branch
- **`develop`** - Latest build from develop branch  
- **`v1.0.0`** - Semantic version tags
- **`main-abc1234`** - Branch + commit SHA

## 🔒 Security

- All images are scanned for vulnerabilities using Trivy
- Images are signed with build provenance attestations

## 🏗️ Build Information

Images are automatically built from the [stratastore-manager](https://github.com/StrataFusion-Networks/stratastore-manager) repository.

### Supported Architectures
- `linux/amd64` (x86_64)
- `linux/arm64` (ARM64/AArch64)

---

**StrataFusion Networks** - Enterprise Storage Solutions
