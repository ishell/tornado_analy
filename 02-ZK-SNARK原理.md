# 第二章 ZK-SNARK 原理详解

## 2.1 零知识证明基础

### 2.1.1 什么是零知识证明？

零知识证明（Zero-Knowledge Proof，简称 ZKP）是一种密码学技术，允许证明者向验证者证明某个陈述的真实性，而无需透露任何额外信息。

用一个经典的例子来说明：

> **阿里巴巴的洞穴**
>
> 想象一个环形洞穴，有一个入口和两条分支通道（A 和 B），它们在深处通过一扇魔法门相连。证明者 Peggy 声称知道打开魔法门的咒语，但她不想告诉验证者 Victor 这个咒语。
>
> 验证过程：
> 1. Victor 站在洞穴入口，看不到两条分支
> 2. Peggy 进入洞穴，随机选择一条通道（A 或 B）
> 3. Victor 走到入口处，大声喊出"从 A 出来"或"从 B 出来"
> 4. 如果 Peggy 真的知道咒语，她总能从 Victor 要求的通道出来（必要时穿过魔法门）
> 5. 重复多次后，Victor 确信 Peggy 知道咒语

这个过程满足了零知识证明的三个核心特性：

### 2.1.2 三个核心特性

| 特性 | 英文 | 含义 |
|------|------|------|
| **完备性** | Completeness | 如果陈述为真，诚实的证明者总能说服验证者 |
| **可靠性** | Soundness | 如果陈述为假，作弊的证明者无法说服验证者（概率极低） |
| **零知识性** | Zero-Knowledge | 验证者除了"陈述为真"外，学不到任何额外信息 |

### 2.1.3 零知识证明的分类

```
零知识证明
├── 交互式证明
│   └── 需要证明者和验证者多次交互
│
└── 非交互式证明 (NIZK)
    ├── 零知识
    │   └── 不揭示任何额外信息
    │
    └── zk-SNARK
        ├── Succinct：证明简洁（几百字节）
        ├── Non-interactive：非交互式
        ├── ARgument：论证（计算可靠性）
        └── of Knowledge：知识证明
```

## 2.2 ZK-SNARK 详解

### 2.2.1 什么是 ZK-SNARK？

**ZK-SNARK**（Zero-Knowledge Succinct Non-Interactive Argument of Knowledge）是一类零知识证明系统，具有以下特点：

- **Succinct（简洁）**：证明大小通常是几百字节，验证时间是毫秒级
- **Non-Interactive（非交互）**：证明者只需发送一条消息，无需多轮交互
- **Argument（论证）**：基于计算假设，如果证明者有无限算力可能作弊
- **of Knowledge（知识证明）**：证明者确实"知道"某些秘密信息

### 2.2.2 ZK-SNARK 的工作流程

```
┌─────────────────────────────────────────────────────────────┐
│                      可信设置阶段                            │
│  (Trusted Setup)                                            │
│                                                             │
│   电路 C  ──────▶  生成密钥对 (PK, VK)                       │
│                                                             │
│   PK = Proving Key（证明密钥，用于生成证明）                  │
│   VK = Verification Key（验证密钥，用于验证证明）             │
│                                                             │
│   注意：如果可信设置被破坏，可以生成假证明！                   │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                      证明生成阶段                            │
│                                                             │
│   输入：                                                    │
│   - 电路 C                                                  │
│   - 公开输入 x                                              │
│   - 秘密输入 w（witness）                                   │
│   - 证明密钥 PK                                             │
│                                                             │
│   输出：                                                    │
│   - 证明 π                                                  │
│                                                             │
│   证明者证明：我知道存在 w，使得 C(x, w) = true              │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                      证明验证阶段                            │
│                                                             │
│   输入：                                                    │
│   - 证明 π                                                  │
│   - 公开输入 x                                              │
│   - 验证密钥 VK                                             │
│                                                             │
│   输出：                                                    │
│   - true/false                                              │
│                                                             │
│   验证者检查：证明是否有效                                   │
└─────────────────────────────────────────────────────────────┘
```

### 2.2.3 为什么选择 Groth16？

在 Tornado Cash 中使用的 ZK-SNARK 方案是 **Groth16**，这是目前最高效的 SNARK 方案之一。

| 特性 | Groth16 | 其他方案 |
|------|---------|---------|
| 证明大小 | 约 200 字节 | 通常更大 |
| 验证时间 | 毫秒级 | 可能更慢 |
| 链上验证 Gas | 约 20-30 万 | 通常更高 |
| 可信设置 | 电路特定 | 可能通用或不需要 |
| 成熟度 | 生产环境验证 | 各有优劣 |

Groth16 的主要优势在于**证明非常小且验证非常快**，特别适合在以太坊等资源受限的环境中运行。

## 2.3 数学基础

### 2.3.1 有限域

ZK-SNARK 在有限域上工作。有限域是一个包含有限个元素的集合，定义了加法和乘法运算。

Tornado Cash 使用的 BN254 曲线定义在以下素数域上：

```
FIELD_SIZE = 21888242871839275222246405745257275088548364400416034343698204186575808495617
```

这是一个非常大的素数，约等于 2^254。

有限域中的运算满足：

- **封闭性**：域中两个元素的运算结果仍在域中
- **逆元存在**：每个非零元素都有乘法逆元
- **模运算**：所有运算结果都对素数 p 取模

### 2.3.2 椭圆曲线

椭圆曲线密码学是 ZK-SNARK 的数学基础。

**椭圆曲线方程**（Weierstrass 形式）：
```
y² = x³ + ax + b
```

**BN254 曲线**使用的参数：
```
y² = x³ + 3  (即 a = 0, b = 3)
```

椭圆曲线上的点可以定义**加法运算**：

```
点加法：P + Q = R
- 在椭圆曲线上画一条通过 P 和 Q 的直线
- 这条直线与曲线的第三个交点
- 将这个点关于 x 轴对称，得到 R

点倍乘：P + P = 2P
- 在椭圆曲线上画一条 P 点的切线
- 这条切线与曲线的另一个交点
- 将这个点关于 x 轴对称，得到 2P
```

**标量乘法**是最重要的运算：
```
k * P = P + P + P + ... + P  (k 次)
```

### 2.3.3 双线性配对（Bilinear Pairing）

双线性配对是 Groth16 验证的核心数学工具。

**定义**：双线性配对是一个映射：
```
e: G1 × G2 → GT
```

其中 G1、G2、GT 都是群（这里指椭圆曲线上的点群）。

**关键性质——双线性**：
```
e(P₁ + P₂, Q) = e(P₁, Q) · e(P₂, Q)
e(P, Q₁ + Q₂) = e(P, Q₁) · e(P, Q₂)
```

这意味着：
```
e(a·P, b·Q) = e(P, Q)^(a·b) = e(b·P, a·Q)
```

**这个性质允许我们在"不知道 a 和 b 的情况下"验证 a·b = c·d**。

### 2.3.4 配对在证明验证中的应用

假设我们要证明"我知道 x，使得 x·P = Q"，而不想揭示 x。

**验证方程**：
```
e(Q, H) = e(P, x·H)
```

由于双线性：
```
e(Q, H) = e(x·P, H) = e(P, H)^x = e(P, x·H)
```

验证者只需要：
1. 检查 e(Q, H) 是否等于 e(P, x·H)
2. 而不需要知道 x 的值！

这就是零知识证明验证的数学基础。

## 2.4 Groth16 算法

### 2.4.1 Groth16 的结构

Groth16 证明由三个椭圆曲线点组成：

```
证明 π = (A, B, C)

其中：
- A ∈ G1（G1 群上的点）
- B ∈ G2（G2 群上的点）
- C ∈ G1（G1 群上的点）
```

在 Tornado Cash 中，证明被编码为 8 个 uint256（每个点需要两个坐标）：

```solidity
// Verifier.sol 中的证明结构
struct Proof {
    Pairing.G1Point A;   // (p[0], p[1])
    Pairing.G2Point B;   // ([p[2], p[3]], [p[4], p[5]])
    Pairing.G1Point C;   // (p[6], p[7])
}
```

### 2.4.2 Groth16 验证方程

Groth16 的验证方程是：

```
e(-A, B) · e(α, β) · e(∑(c_i·IC_i), γ) · e(C, δ) = 1
```

其中：
- `e` 是双线性配对函数
- `α, β, γ, δ` 是验证密钥中的元素
- `IC_i` 是验证密钥中的 IC 数组
- `c_i` 是公开输入

**用代码表示**：

```solidity
// Verifier.sol 中的验证
return Pairing.pairing(
    Pairing.negate(_proof.A),  // -A
    _proof.B,                   // B
    vk.alfa1,                   // α
    vk.beta2,                   // β
    vk_x,                       // ∑(c_i·IC_i)
    vk.gamma2,                  // γ
    _proof.C,                   // C
    vk.delta2                   // δ
);
```

### 2.4.3 公开输入的处理

公开输入被编码到验证方程中：

```solidity
// 计算 vk_x = IC[0] + c_1·IC[1] + c_2·IC[2] + ...
Pairing.G1Point memory vk_x = Pairing.G1Point(0, 0);
vk_x = Pairing.plus(vk_x, vk.IC[0]);

for (uint256 i = 0; i < input.length; i++) {
    require(input[i] < SNARK_SCALAR_FIELD, "verifier-gte-snark-scalar-field");
    vk_x = Pairing.plus(vk_x, Pairing.scalar_mul(vk.IC[i + 1], input[i]));
}
```

## 2.5 可信设置（Trusted Setup）

### 2.5.1 为什么需要可信设置？

Groth16 需要一个可信的初始化过程，生成证明密钥和验证密钥：

```
可信设置产生：
- τ（有毒废料，必须销毁）
- PK（证明密钥，公开）
- VK（验证密钥，公开）
```

**有毒废料问题**：如果 τ 没有被销毁，知道 τ 的人可以生成任意假证明！

### 2.5.2 Tornado Cash 的可信设置

Tornado Cash 使用了多方计算（MPC）仪式来生成可信设置：

```
参与者 1 ────┐
参与者 2 ────┼──▶ 联合计算 ──▶ (PK, VK)
参与者 3 ────┤
   ...       │
参与者 n ────┘

只要至少一个参与者是诚实的并销毁了自己的份额，
有毒废料就无法被重建。
```

可信设置的结果被硬编码在 `Verifier.sol` 的 `verifyingKey()` 函数中：

```solidity
function verifyingKey() internal pure returns (VerifyingKey memory vk) {
    vk.alfa1 = Pairing.G1Point(
        uint256(20692898189092739278193869274495556617788530808486270118371701516666252877969),
        uint256(11713062878292653967971378194351968039596396853904572879488166084231740557279)
    );
    // ... 其他验证密钥参数
}
```

### 2.5.3 Perpetual Powers of Tau

Tornado Cash 参与了名为 "Perpetual Powers of Tau" 的可信设置仪式，这是一个持续进行的多方计算，任何人都可以参与贡献随机性。

这个仪式的特点：

1. **开放参与**：任何人都可以参与贡献随机性
2. **持续进行**：仪式可以持续进行，不断增强安全性
3. **可验证**：所有参与都是公开且可验证的

## 2.6 Tornado Cash 的电路

### 2.6.1 withdraw.circom 电路分析

Tornado Cash 的取款电路定义在 `circuits/withdraw.circom` 中：

```circom
template Withdraw(levels) {
    // 公开输入
    signal input root;              // 默克尔根
    signal input nullifierHash;     // 空值器哈希
    signal input recipient;         // 收款地址
    signal input relayer;           // 中继器地址
    signal input fee;               // 手续费
    signal input refund;            // 退款金额

    // 私密输入
    signal private input nullifier; // 空值器
    signal private input secret;    // 密钥
    signal private input pathElements[levels];  // 默克尔路径元素
    signal private input pathIndices[levels];   // 默克尔路径索引

    // ... 电路逻辑
}
```

**电路要证明的陈述**：

> 我知道 (nullifier, secret, pathElements, pathIndices)，使得：
> 1. PedersenHash(nullifier) == nullifierHash
> 2. PedersenHash(nullifier, secret) 在以 root 为根的默克尔树中
> 3. recipient, relayer, fee, refund 被正确包含在证明中

### 2.6.2 CommitmentHasher 组件

```circom
template CommitmentHasher() {
    signal input nullifier;
    signal input secret;
    signal output commitment;
    signal output nullifierHash;

    component commitmentHasher = Pedersen(496);
    component nullifierHasher = Pedersen(248);

    // commitment = Pedersen(nullifier || secret)
    // nullifierHash = Pedersen(nullifier)
}
```

### 2.6.3 防止篡改的约束

```circom
// 这些约束确保公开输入不能被篡改
signal recipientSquare;
signal feeSquare;
signal relayerSquare;
signal refundSquare;

recipientSquare <== recipient * recipient;
feeSquare <== fee * fee;
relayerSquare <== relayer * relayer;
refundSquare <== refund * refund;
```

这些平方操作看似无意义，但实际上是为了：

1. 防止编译器优化掉这些信号
2. 确保 recipient, fee 等值被包含在电路约束中
3. 如果有人修改了这些公开输入，证明将无法通过验证

## 2.7 以太坊预编译合约

### 2.7.1 为什么需要预编译？

椭圆曲线运算在普通 EVM 中非常昂贵。为了支持 ZK-SNARK 验证，以太坊引入了几个预编译合约：

| 地址 | 名称 | 功能 | Gas |
|------|------|------|-----|
| 0x06 | ecAdd | G1 点加法 | 150 |
| 0x07 | ecMul | G1 标量乘法 | 6,000 |
| 0x08 | ecPairing | 配对运算 | 45,000 + 34,000*n |

### 2.7.2 Verifier.sol 中的使用

```solidity
// G1 点加法
function plus(G1Point memory p1, G1Point memory p2) internal view returns (G1Point memory r) {
    uint256[4] memory input;
    input[0] = p1.X;
    input[1] = p1.Y;
    input[2] = p2.X;
    input[3] = p2.Y;

    assembly {
        success := staticcall(sub(gas(), 2000), 6, input, 0xc0, r, 0x60)
    }
}

// G1 标量乘法
function scalar_mul(G1Point memory p, uint256 s) internal view returns (G1Point memory r) {
    uint256[3] memory input;
    input[0] = p.X;
    input[1] = p.Y;
    input[2] = s;

    assembly {
        success := staticcall(sub(gas(), 2000), 7, input, 0x80, r, 0x60)
    }
}

// 配对运算
function pairing(...) internal view returns (bool) {
    // 准备 24 个 uint256（4 对点，每对 6 个值）
    assembly {
        success := staticcall(sub(gas(), 2000), 8, add(input, 0x20), mul(inputSize, 0x20), out, 0x20)
    }
}
```

## 2.8 本章小结

本章我们深入探讨了 ZK-SNARK 的原理：

1. **零知识证明基础**：三个核心特性（完备性、可靠性、零知识性）
2. **ZK-SNARK 特点**：简洁、非交互、论证、知识证明
3. **数学基础**：有限域、椭圆曲线、双线性配对
4. **Groth16 算法**：证明结构、验证方程、公开输入处理
5. **可信设置**：有毒废料问题、MPC 仪式
6. **电路设计**：withdraw.circom 的结构和约束
7. **以太坊支持**：预编译合约的使用

理解这些原理后，我们就能明白 Tornado Cash 的取款验证是如何工作的：用户提交一个 Groth16 证明，证明自己知道某个承诺的密钥，而合约通过配对运算验证证明的有效性，同时不揭示任何关于具体承诺的信息。
