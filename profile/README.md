<div align="center">

```
╔═══════════════════════════════════════════════════════════════════════════════╗
║                                                                               ║
║    ██████╗ ██╗████████╗███████╗ █████╗  ██████╗ ███████╗                      ║
║    ██╔══██╗██║╚══██╔══╝██╔════╝██╔══██╗██╔════╝ ██╔════╝                      ║
║    ██████╔╝██║   ██║   ███████╗███████║██║  ███╗█████╗                        ║
║    ██╔══██╗██║   ██║   ╚════██║██╔══██║██║   ██║██╔══╝                        ║
║    ██████╔╝██║   ██║   ███████║██║  ██║╚██████╔╝███████╗                      ║
║    ╚═════╝ ╚═╝   ╚═╝   ╚══════╝╚═╝  ╚═╝ ╚═════╝ ╚══════╝                      ║
║                                                                               ║
║                 The Economic Heart of Decentralized Compute                   ║
║                                                                               ║
╠═══════════════════════════════════════════════════════════════════════════════╣
║                                                                               ║
║    ███╗   ██╗███████╗████████╗██╗    ██╗ ██████╗ ██████╗ ██╗  ██╗            ║
║    ████╗  ██║██╔════╝╚══██╔══╝██║    ██║██╔═══██╗██╔══██╗██║ ██╔╝            ║
║    ██╔██╗ ██║█████╗     ██║   ██║ █╗ ██║██║   ██║██████╔╝█████╔╝             ║
║    ██║╚██╗██║██╔══╝     ██║   ██║███╗██║██║   ██║██╔══██╗██╔═██╗             ║
║    ██║ ╚████║███████╗   ██║   ╚███╔███╔╝╚██████╔╝██║  ██║██║  ██╗            ║
║    ╚═╝  ╚═══╝╚══════╝   ╚═╝    ╚══╝╚══╝  ╚═════╝ ╚═╝  ╚═╝╚═╝  ╚═╝            ║
║                                                                               ║
║       Verifiable GPU Compute • ZK Proofs • TEE Attestation • Starknet         ║
║                                                                               ║
╚═══════════════════════════════════════════════════════════════════════════════╝
```

# BitSage Network

**Verifiable Compute Network for Confidential Data Pipelines**

[![Website](https://img.shields.io/badge/Website-bitsage.network-blue?style=for-the-badge)](https://bitsage.network)
[![Discord](https://img.shields.io/badge/Discord-Join_Us-5865F2?style=for-the-badge&logo=discord)](https://discord.gg/QAXDpa7F5K)
[![Twitter](https://img.shields.io/badge/Twitter-@bitsagenetwork-1DA1F2?style=for-the-badge&logo=twitter)](https://twitter.com/bitsagenetwork)
[![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](LICENSE)

*Built on Starknet | Powered by TEEs (TDX/SEV/H100) | GPU-Accelerated STWO Proofs*

</div>

---

## 🌟 **What is BitSage?**

BitSage is a **Verifiable Compute Network** that provides **hardware-grade privacy** and **cryptographic proof** for data pipelines, AI/ML workloads, and confidential virtual machines. 

We enable enterprises and data scientists to run sensitive computations with **zero trust** - every operation is cryptographically verified and attested by **Trusted Execution Environments (TEEs)**.

### 🎯 **Our Moat: Verifiable Data Gravity**

Unlike generic GPU networks, BitSage specializes in:
- ✅ **Verifiable ETL** - Prove data transformations are correct
- ✅ **Confidential SQL** - Run analytics on encrypted data lakes
- ✅ **TEE-Backed Training** - Train ML models in hardware-isolated environments
- ✅ **Signed AI Art** - Cryptographically prove AI-generated content origin

---

## 🏗️ **Architecture**

```mermaid
graph TB
    A[Frontend - Mission Control] --> B[Smart Contracts - Starknet]
    B --> C[Coordinator Node]
    C --> D[Worker Node 1 - H100 + TDX]
    C --> E[Worker Node 2 - RTX 4090 + CPU TEE]
    C --> F[Worker Node N - Cloud GPU]
    
    D --> G[DataFusion SQL Engine]
    D --> H[TEE Attestation]
    E --> I[Secure Model Executor]
    F --> J[Multi-Cloud Orchestration]
    
    style A fill:#667eea
    style B fill:#764ba2
    style D fill:#f093fb
    style E fill:#4facfe
    style F fill:#00f2fe
```

---

## 📦 **Core Repositories**

### 🦀 **[rust-node](https://github.com/Bitsage-Network/rust-node)** — Obelysk Protocol
GPU Worker Node with verifiable compute capabilities.

**Tech**: Rust, CUDA, DataFusion, libp2p, Arrow
**Features**: GPU-accelerated proving, TEE attestation, Starknet multicall, Fee distribution

### ⚡ **[stwo-gpu](https://github.com/Bitsage-Network/stwo-gpu)** — STWO Prover
GPU-optimized Circle STARK prover (fork of StarkWare's Stwo).

**Tech**: Rust, CUDA, Circle STARKs
**Features**: GPU FRI folding, Memory pooling, Poseidon252 Merkle, On-chain verification

### 🏛️ **[BitSage-Cairo-Smart-Contracts](https://github.com/Bitsage-Network/BitSage-Cairo-Smart-Contracts)**
On-chain job orchestration and proof verification.

**Tech**: Cairo, Starknet
**Features**: StwoVerifier, PaymentRouter, ProofGatedPayment, OracleWrapper

### 🎨 **[BitSage-WebApp](https://github.com/Bitsage-Network/BitSage-WebApp)**
Mission Control UI for managing verifiable pipelines.

**Tech**: Next.js 15, React 19, Tailwind CSS
**Features**: Pipeline Builder, Job monitoring, Verified Asset Cards, Wallet integration

---

## 🚀 **Key Features**

| Feature | Description | Status |
|---------|-------------|--------|
| **GPU STWO Prover** | Circle STARK proofs on H100 GPUs | ✅ Live |
| **On-Chain Verification** | StwoVerifier contract on Starknet | ✅ Live |
| **Fee Distribution** | 80% worker / 20% protocol split | ✅ Live |
| **TEE Attestation** | Intel TDX, AMD SEV-SNP, NVIDIA H100 | ✅ Live |
| **DataFusion SQL** | Zero-copy, columnar SQL execution | ✅ Live |
| **Starknet Multicall** | 4-call pipeline with 12 events/TX | ✅ Live |
| **SAGE Token** | Native token for payments & staking | ✅ Deployed |
| **FHE Compute** | Encrypted AI inference | 🚧 Roadmap |

---

## 🎓 **Use Cases**

### 🏢 **Enterprise Data Pipelines**
Run sensitive ETL jobs with cryptographic proof of correctness. Perfect for:
- Financial data processing
- Healthcare analytics
- Supply chain verification

### 🧠 **Verifiable AI Training**
Train ML models on confidential data with hardware-grade privacy:
- Medical AI models
- Financial fraud detection
- Private recommendation systems

### 🎨 **Signed Digital Art**
Create provably authentic AI-generated content:
- NFT art with origin proofs
- Deepfake detection
- Content authenticity verification

---

## 🛠️ **Tech Stack**

<div align="center">

| Layer | Technologies |
|-------|-------------|
| **Blockchain** | Starknet, Cairo |
| **Compute** | Rust, DataFusion, Apache Arrow |
| **Security** | Intel TDX, AMD SEV-SNP, NVIDIA H100 TEE |
| **Networking** | libp2p, P2P Gossip |
| **Frontend** | Next.js 15, React 19, TypeScript |
| **Cloud** | AWS, Azure, GCP, IBM |
| **Proofs** | EZKL, Giza, TLSNotary |

</div>

---

## 📈 **Network Statistics**

<div align="center">

| Metric | Value |
|--------|-------|
| **Repos** | 5 active |
| **Proofs Verified** | 8/10 on Sepolia |
| **Events per TX** | 12 |
| **GPU Proving** | 21ms - 1,107ms |
| **Status** | Sepolia Live |

</div>

---

## 🤝 **Get Involved**

### 🌐 **Community**
- [Discord](https://discord.gg/QAXDpa7F5K) - Join our community
- [Twitter/X](https://twitter.com/bitsagenetwork) - Follow for updates
- [LinkedIn](https://linkedin.com/company/bitsagenetwork) - Professional network

### 💻 **Developers**
- Read our [Contributing Guide](https://github.com/Bitsage-Network/.github/blob/main/CONTRIBUTING.md)
- Check out [Good First Issues](https://github.com/search?q=org%3ABitsage-Network+label%3A%22good+first+issue%22&type=issues)
- Join our [Dev Discord Channel](https://discord.gg/QAXDpa7F5K)

### 🎯 **Quickstart**
```bash
# Clone the repos
git clone https://github.com/Bitsage-Network/rust-node.git
git clone https://github.com/Bitsage-Network/BitSage-Cairo-Smart-Contracts.git
git clone https://github.com/Bitsage-Network/BitSage-WebApp.git

# Run locally (see individual READMEs for details)
```

---

## 🗺️ **Roadmap**

### ✅ **Phase 1: Foundation** (Q4 2024)
- [x] Core Rust node architecture
- [x] Cairo smart contracts
- [x] Frontend UI/UX
- [x] TEE integration (TDX/SEV)
- [x] DataFusion SQL engine

### ✅ **Phase 2: GPU Proving** (Q1 2025)
- [x] Deploy to Starknet Sepolia
- [x] GPU-accelerated STWO prover
- [x] On-chain proof verification (StwoVerifier)
- [x] Fee distribution (80% worker / 20% protocol)
- [x] 8/10 proofs verified on Sepolia

### 🚧 **Phase 3: Mainnet Prep** (Q1-Q2 2025)
- [ ] Mainnet contract deployment
- [ ] 100+ GPU worker nodes
- [ ] Enterprise partnerships
- [ ] Public mainnet launch

### 🔮 **Phase 4: Scale** (Q3 2025)
- [ ] FHE compute (encrypted AI inference)
- [ ] Multi-cloud GPU fleet
- [ ] Governance (DAO)
- [ ] 1000+ worker nodes

---

## 📄 **Documentation**

- [Architecture Overview](https://github.com/Bitsage-Network/rust-node/blob/main/docs/architecture.md)
- [API Reference](https://docs.bitsage.network/api)
- [Smart Contract Docs](https://github.com/Bitsage-Network/BitSage-Cairo-Smart-Contracts/blob/main/README.md)
- [Frontend Guide](https://github.com/Bitsage-Network/BitSage-WebApp/blob/main/README.md)

---

## 📫 **Contact**

- **Email**: hello@bitsage.network
- **Twitter/X**: [@bitsagenetwork](https://twitter.com/bitsagenetwork)
- **Discord**: [discord.gg/QAXDpa7F5K](https://discord.gg/QAXDpa7F5K)
- **LinkedIn**: [company/bitsagenetwork](https://linkedin.com/company/bitsagenetwork)

---

<div align="center">

### 🌟 **Star our repos to support the project!**

[![Rust Node](https://img.shields.io/github/stars/Bitsage-Network/rust-node?style=social)](https://github.com/Bitsage-Network/rust-node)
[![Smart Contracts](https://img.shields.io/github/stars/Bitsage-Network/BitSage-Cairo-Smart-Contracts?style=social)](https://github.com/Bitsage-Network/BitSage-Cairo-Smart-Contracts)
[![WebApp](https://img.shields.io/github/stars/Bitsage-Network/BitSage-WebApp?style=social)](https://github.com/Bitsage-Network/BitSage-WebApp)

---

**Built with ❤️ by the BitSage Team**

*Verifiable Compute • Confidential Data • Hardware-Grade Privacy*

</div>

