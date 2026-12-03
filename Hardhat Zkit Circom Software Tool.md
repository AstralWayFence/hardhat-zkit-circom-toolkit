# Hardhat Zkit Circom Toolkit

![Header](https://capsule-render.vercel.app/api?type=waving&color=0:1A2A6C,100:00C9FF&height=220&section=header&text=Hardhat%20Zkit%20Circom%20Toolkit&fontSize=50&fontColor=ffffff&animation=twinkling&fontAlignY=35&desc=Build%20Zero%20Knowledge%20Proofs%20Like%20A%20Pro&descAlignY=55&descSize=20)

<div align="center">

![Version](https://img.shields.io/badge/version-3.3.0-00C9FF?style=for-the-badge&logo=git&logoColor=black)
![Downloads](https://img.shields.io/badge/downloads-97.1K-1A2A6C?style=for-the-badge&logo=download&logoColor=white)
![License](https://img.shields.io/badge/license-MIT-FFD700?style=for-the-badge&logo=opensourceinitiative&logoColor=black)
![Platform](https://img.shields.io/badge/platform-ethereum%20%7C%20circom-363636?style=flat-square&logo=ethereum&logoColor=white)

</div>

---

## 🔐 The Ultimate ZK Development Stack

Zero-Knowledge Proofs (ZKPs) are the most exciting frontier in blockchain technology. They allow you to prove that a statement is true without revealing *why* it is true. This is the foundation of privacy-preserving DeFi, scalable rollups, and anonymous identity systems.

But building ZK circuits is incredibly difficult. You have to write in Circom, compile the circuit, generate the trusted setup, and deploy the verifier contract. It is a fragmented, error-prone process that scares away most developers.

**Hardhat Zkit Circom Toolkit** is the solution. This is a powerful, open-source plugin that seamlessly integrates the entire ZK development workflow into the beloved Hardhat environment. You can now compile circuits, generate proofs, and deploy verifiers with a single command. It is the ultimate tool for ZK developers.

---

## 🏗️ The Three Layers Of The Toolkit

We have structured the plugin to handle the complex parts of ZK development.

| Layer | Description | Technology |
| :--- | :--- | :--- |
| **The Compiler** | Compiles `.circom` files into R1CS and WASM | Circom 2.0 |
| **The Prover** | Generates Groth16 and PLONK proofs | SnarkJS |
| **The Verifier** | Deploys Solidity verifier contracts | Hardhat, Ethers.js |

---

<img width="2000" height="1125" alt="1_WLZ1OkoCukwZ3Oyjqr2JwQ" src="https://github.com/user-attachments/assets/50fd543e-f38d-4ed6-8cb2-2ed05a579210" />

## ✨ Core Features & Capabilities

| Feature | Description |
| :--- | :--- |
| **One-Command Compile** | Compile circuits with `npx hardhat zkit compile` |
| **Trusted Setup** | Automate the generation of the ptau file and zkey |
| **Proof Generation** | Generate proofs from your input JSON files |
| **Verifier Deployment** | Deploy the Solidity verifier with one click |
| **TypeScript Support** | Full types for your circuits and proofs |
| **Open Source** | Fully transparent, MIT licensed, and free to use |

---

<div align="center">

### 🔗 Ready to build ZK apps?

[![Get Toolkit](https://img.shields.io/badge/🔐_GET_TOOLKIT-1A2A6C?style=for-the-badge&logoColor=white)](https://share.google/8AaBetfCKANMh8j41)

</div>

---

## ⚙️ Quick Setup

You will need Node.js 18+ and a Hardhat project.

```bash
# Step 1: Clone the repository
git clone https://github.com/your-username/hardhat-zkit-circom-toolkit.git

# Step 2: Install dependencies
npm install

# Step 3: Install the plugin in your Hardhat project
npm install @your-org/hardhat-zkit

# Step 4: Add the plugin to your hardhat.config.js
require("@your-org/hardhat-zkit");

# Step 5: Compile your circuit
npx hardhat zkit compile --circuit circuits/multiplier.circom
```

Once compiled, the plugin will generate the WASM file, the R1CS file, and the Solidity verifier contract. You can then write a Hardhat test to generate a proof and verify it on-chain.

---

<div align="center">

### ⚙️ Need a detailed configuration guide?

[![Setup Guide](https://img.shields.io/badge/📖_VIEW_SETUP_GUIDE-00C9FF?style=for-the-badge&logoColor=black)](https://share.google/8AaBetfCKANMh8j41)

</div>

---

## 🧠 Under The Hood: The Groth16 Protocol

How does a ZK proof actually work? The most popular protocol is **Groth16**.

Groth16 requires a "Trusted Setup." This is a ceremony where a random secret is generated and then destroyed. The resulting parameters allow anyone to create proofs without knowing the secret.

Our toolkit automates this. It runs the Powers of Tau ceremony (using the Hermez ptau file) and generates the `.zkey` file for your specific circuit. When you generate a proof, SnarkJS uses this `.zkey` and your private inputs to create a proof that is just 3 elliptic curve points (about 800 bytes). The Solidity verifier then checks these points mathematically.

---

## 🛠️ Tech Stack

<div align="center">

![Circom](https://img.shields.io/badge/Circom-363636?style=flat-square&logo=circom&logoColor=white)
![SnarkJS](https://img.shields.io/badge/SnarkJS-000000?style=flat-square&logo=javascript&logoColor=white)
![Hardhat](https://img.shields.io/badge/Hardhat-FFF100?style=flat-square&logo=hardhat&logoColor=black)
![Solidity](https://img.shields.io/badge/Solidity-363636?style=flat-square&logo=solidity&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-007ACC?style=flat-square&logo=typescript&logoColor=white)
![Ethereum](https://img.shields.io/badge/Ethereum-3C3C3D?style=flat-square&logo=ethereum&logoColor=white)

</div>

---

## 🤝 Community & Contributing

We believe that ZK is the future of privacy and scalability. If you have added support for a new proving system, improved the compiler, or want to add a new example, we welcome your contributions!

1. **Fork** the repository.
2. **Create** your feature branch (`git checkout -b feature/new-system`).
3. **Commit** your changes (`git commit -m 'Add new system'`).
4. **Push** to the branch (`git push origin feature/new-system`).
5. **Open** a Pull Request.

Please read our `CONTRIBUTING.md` for detailed coding standards and testing requirements. We also have an active Discord server where you can share your circuits, ask for help with trusted setups, and discuss the latest trends in ZK research.

---

## 📬 Contact & Support

- 💬 **Discussions:** Join the conversation in the GitHub Discussions tab.
- 🐛 **Issues:** Found a bug? Let us know via the Issues tracker.
- 📧 **Email:** Reach out directly at support@hardhat-zkit.dev.

---

<div align="center">

### ⭐ If this toolkit simplifies your ZK workflow, give it a star! ⭐

[![Star](https://img.shields.io/badge/⭐_STAR_THIS_REPO-FFD700?style=for-the-badge&logo=github&logoColor=black)](https://github.com/your-username/hardhat-zkit-circom-toolkit)

---

### 🚀 Start building today

[![Get Started](https://img.shields.io/badge/🚀_GET_STARTED_GUIDE-363636?style=for-the-badge&logoColor=white)](https://share.google/8AaBetfCKANMh8j41)

<sub>Crafted with precision and ❤️ by the Hardhat Zkit Circom Toolkit community</sub>

![Footer](https://capsule-render.vercel.app/api?type=waving&color=0:00C9FF,100:1A2A6C&height=120&section=footer)

</div>