# 🎰 Decentralized Raffle — Smart Contract (Solidity + Foundry)

A provably fair, on-chain raffle system built in Solidity as part of my self-directed transition into **Web3 development and smart contract security**.

---

## 📌 What this project does

This is a decentralized lottery where:

- Users pay an entrance fee in ETH to register
- All participants are tracked on-chain using a dynamic array
- A random winner is selected (using Chainlink VRF for verifiable randomness)
- The winner receives the full ETH prize automatically

No middleman. No trust required. The contract handles everything.

---

## 🧠 What I am learning

This project is part of my hands-on Solidity learning path. Through building it, I am practicing:

- **Solidity fundamentals**: state variables, visibility, `payable` functions, custom errors, events
- **Data structure decisions**: when to use `mapping` vs `array` and why it matters (e.g., you can't pick a random element from a mapping — it has no index)
- **Storage layout**: understanding `s_` (storage) and `i_` (immutable) naming conventions and their gas implications
- **Foundry testing**: writing unit and fuzz tests with `vm.prank`, `vm.deal`, `vm.expectRevert`, and `vm.expectEmit`
- **Chainlink VRF**: integrating off-chain randomness in a trust-minimized way
- **Security mindset**: reviewing each function for reentrancy, access control issues, and incorrect state transitions

---

## 🛠️ Tech stack

| Tool               | Purpose                            |
| ------------------ | ---------------------------------- |
| Solidity `^0.8.x`  | Smart contract language            |
| Foundry            | Compile, test, deploy              |
| Chainlink VRF v2.5 | Verifiable random winner selection |
| Git + GitHub       | Version control and portfolio      |

---

## 📂 Project structure

```
├── src/
│   └── Raffle.sol          # Main contract
├── test/
│   └── RaffleTest.t.sol    # Foundry test suite
├── script/
│   └── DeployRaffle.s.sol  # Deployment script
└── README.md
```

---

## 🚀 How to run

```bash
# Install dependencies
forge install

# Run tests
forge test -vvv

# Deploy to local anvil node
anvil
forge script script/DeployRaffle.s.sol --rpc-url http://localhost:8545 --broadcast
```

---

## 📈 My learning path

I am following a structured roadmap toward **smart contract auditing**:

1. ✅ Solidity fundamentals (this project)
2. ✅ Off-chain signing, assembly, storage slots
3. 🔄 Cyfrin Updraft — Security & Auditing track
4. ⏳ CodeHawks First Flights (competitive audits)
5. ⏳ SSCD+ certification
6. ⏳ Code4rena / Sherlock / Immunefi

I write a Foundry test suite for every contract I study — not just to verify behavior, but to practice reading code the way an auditor would.

---

## 👤 About me

I am a data scientist with advanced Python skills, transitioning into Web3 development and smart contract security. I come from a strong analytical background, which helps me think precisely about edge cases, state transitions, and protocol economics.

- 🐙 GitHub: [github.com/ichbinzeed](https://github.com/ichbinzeed)
- 💼 LinkedIn: [linkedin.com/in/ichbinzeed](https://www.linkedin.com/in/ichbinzeed)

---

_Built while studying the [Cyfrin Updraft](https://updraft.cyfrin.io/) curriculum — Patrick Collins' Solidity course._
