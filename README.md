# Redoubt Scoop Bucket

Official Scoop bucket for Redoubt CySec packages.

## Installation

Add this bucket to Scoop:

```powershell
scoop bucket add redoubt https://github.com/redoubt-cysec/scoop-bucket
```

## Packages

### provenance-demo

Demo CLI showcasing supply chain security and provenance features.

**Install:**
```powershell
scoop install provenance-demo
```

**Features:**
- 🔒 Cryptographically signed releases
- 📦 SBOM (Software Bill of Materials) included
- 🔍 Vulnerability scanning
- ✅ Reproducible builds
- 📝 Build provenance attestations

**Usage:**
```powershell
provenance-demo --version
provenance-demo hello World
provenance-demo verify
```

## About

This bucket is automatically updated by the [provenance-template](https://github.com/redoubt-cysec/provenance-template) release workflow.

All packages include:
- Cryptographic signatures
- SBOMs in CycloneDX format
- Build provenance attestations
- Reproducibility verification scripts
