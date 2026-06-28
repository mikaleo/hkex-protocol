# HKEX Protocol (Hardware Key EXchange)
An open-source, zero-trust, and fully air-gapped protocol standard for cryptographic key sharding, dynamic transport, and secure peer-to-peer verification across heterogeneous hardware wallets.

一个开源、零信任、完全空气隔离的协议标准，用于跨异构硬件钱包的密码学密钥分片、动态传输及安全的点对点验证。

---

## 🌐 English Specification

### 1. Abstract
The Hardware Key EXchange (HKEX) protocol defines a structured cryptographic pipeline to securely split, transmit, and recombine private key material between isolated physical hardware devices. By leveraging Threshold Cryptography and Animated Uniform Resources (UR) QR standards, HKEX prevents side-channel attacks and eliminates reliance on centralized cloud backups or vulnerable single-token physical cards.

### 2. Protocol Stack
*   **Mathematical Layer:** Leverages Shamir's Secret Sharing over finite fields $GF(2^8)$ and $GF(2^{256})$ to guarantee information-theoretic security.
*   **Presentation Layer:** Implements `ur:crypto-hdkey` and `ur:crypto-ecokey` specifications for serialized object transport via sequential animated QR codes.
*   **Security Boundary:** Restricts execution exclusively to Secure Enclaves / TEE (Trusted Execution Environments) on target devices.

### 3. Repository Roadmap
- [x] Initial Cryptographic Specification (Draft v0.1.2)
- [ ] Reference Implementation for ARM Cortex-M4 / TrustZone
- [ ] Universal Wrapper for Ledger & Keystone Ecosystems
- [ ] Formal Verification of ZK-Auth Modules

---

## 🇨🇳 中文技术规范

### 1. 摘要
硬件密钥交换（HKEX）协议定义了一套结构化的密码学管道，用于在隔离的物理硬件设备之间安全地分割、传输和重组私钥材料。通过引入门限密码学与动态统一资源（UR）二维码标准，HKEX 有效杜绝了侧信道攻击，并消除了对中心化云端备份或易丢失的单体物理卡片的依赖。

### 2. 协议栈
*   **数学层：** 利用有限域 $GF(2^8)$ 和 $GF(2^{256})$ 上的夏米尔秘密分享算法，确保信息论意义上的绝对安全。
*   **表示层：** 实现 `ur:crypto-hdkey` 与 `ur:crypto-ecokey` 规范，通过序列化的动态动画二维码进行结构化对象传输。
*   **安全边界：** 严格限制协议仅在目标设备的独立安全芯片 / TEE（可信执行环境）内执行。

### 3. 开发路线图
- [x] 初始密码学规范制定 (Draft v0.1.2)
- [ ] 针对 ARM Cortex-M4 / TrustZone 的参考实现
- [ ] 兼容 Ledger 与 Keystone 生态的通用包装层开发
- [ ] ZK-Auth（零知识认证）模块的形式化验证

---

## ⚖️ Legal & Non-Affiliation Notice / 法律声明
The HKEX Protocol is an independent, decentralized open-source technology project initiated by Poly Labs (`poly.eth`). It is strictly focused on hardware cryptocurrency wallet security. This project and its underlying standard have **NO affiliation, connection, sponsorship, or endorsement** with the Hong Kong Exchanges and Clearing Limited (HKEX) or any traditional financial stock exchange. 

HKEX 协议是由 Poly 实验室（`poly.eth`）发起的一个独立的、去中心化开源技术项目，纯粹专注于加密货币硬件钱包的安全技术。本项目及其底层标准与香港交易及结算所有限公司（香港交易所/HKEX）或任何传统金融股票交易所**无任何隶属关系、业务往来、赞助或背书关系**。

## 📬 Contact
Maintained by Poly Labs. Infrastructure resolving under `poly.eth` and `hkex.eth`. Reach out via `@polyethgo` on Twitter/X DMs
