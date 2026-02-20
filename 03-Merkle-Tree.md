# 第三章 Merkle Tree 原理详解

## 3.1 什么是 Merkle Tree？

### 3.1.1 基本概念

Merkle Tree（默克尔树），又称哈希树，是一种树形数据结构，由 Ralph Merkle 于 1979 年提出。它的每个非叶子节点都是其子节点哈希值的组合。

```
                    Root = Hash(Hash12 + Hash34)
                   /                              \
          Hash12 = Hash(H1+H2)            Hash34 = Hash(H3+H4)
             /          \                     /          \
         H1=Hash(L1)  H2=Hash(L2)       H3=Hash(L3)  H4=Hash(L4)
             |            |                 |            |
           L1           L2                L3           L4
         (叶子)        (叶子)            (叶子)        (叶子)
```

### 3.1.2 为什么区块链需要 Merkle Tree？

Merkle Tree 在区块链中有三个关键用途：

| 用途 | 说明 |
|------|------|
| **数据完整性** | 任何数据修改都会导致根哈希变化 |
| **轻量验证** | SPV 客户端只需验证 Merkle 证明，无需下载全部数据 |
| **高效证明** | 可以用 O(log n) 的数据证明某个元素在集合中 |

### 3.1.3 Merkle 证明

要证明某个叶子节点在树中，只需要提供：

1. 叶子节点的值
2. 从叶子到根路径上的兄弟节点
3. 计算出的根与已知根比较

```
证明 L3 在树中：

提供：
- L3（待证明的叶子）
- H4（L3 的兄弟）
- Hash12（Hash34 的兄弟）

验证过程：
1. 计算 H3 = Hash(L3)
2. 计算 Hash34 = Hash(H3 + H4)
3. 计算 Root = Hash(Hash12 + Hash34)
4. 比较计算出的 Root 与已知 Root
```

## 3.2 Tornado Cash 的 Merkle Tree 设计

### 3.2.1 稀疏 Merkle Tree

Tornado Cash 使用的是**稀疏 Merkle Tree（Sparse Merkle Tree, SMT）**的概念：

```
特点：
- 固定深度（通常为 20 层）
- 叶子节点按索引位置存储
- 未使用的叶子节点有预计算的默认值
```

这带来的好处：

1. **确定性结构**：树的形状在插入任何数据前就确定了
2. **高效更新**：插入新叶子只需更新 O(log n) 个节点
3. **零值预计算**：所有空叶子的值都是已知的

### 3.2.2 树的参数

```solidity
// MerkleTreeWithHistory.sol
uint32 public levels;  // 树的深度，通常为 20

// 支持的最大叶子数量 = 2^levels
// 对于 20 层：2^20 = 1,048,576 个存款

// 域大小（BN254 曲线的标量域）
uint256 public constant FIELD_SIZE =
    21888242871839275222246405745257275088548364400416034343698204186575808495617;

// 零值（空叶子的默认值）
uint256 public constant ZERO_VALUE =
    21663839004416932945382355908790599225266501822907911457504978515578255421292;
// = keccak256("tornado") % FIELD_SIZE
```

### 3.2.3 Root 历史记录

Tornado Cash 维护一个 root 历史队列，而不是只保存最新的 root：

```solidity
mapping(uint256 => bytes32) public roots;  // root 索引 -> root 值
uint32 public constant ROOT_HISTORY_SIZE = 30;  // 保存最近 30 个 root
uint32 public currentRootIndex = 0;
```

**为什么需要历史记录？**

```
时间线：
t0: 用户存款，root = R1
t1: 其他用户存款，root = R2
t2: 其他用户存款，root = R3
t3: 用户要取款

问题：
- 用户的存款是在 R1 时插入的
- 但取款时最新 root 已经是 R3
- 如果只验证最新 root，用户的证明会失败！

解决：
- 保存最近 30 个 root
- 取款时验证 root 是否在历史记录中
- 这样即使有新存款，旧证明仍然有效
```

## 3.3 合约实现分析

### 3.3.1 数据结构

```solidity
contract MerkleTreeWithHistory {
    IHasher public immutable hasher;  // MiMC 哈希合约

    uint32 public levels;  // 树深度

    // 填充的子树（每层最右边的已填充节点）
    mapping(uint256 => bytes32) public filledSubtrees;

    // root 历史
    mapping(uint256 => bytes32) public roots;
    uint32 public constant ROOT_HISTORY_SIZE = 30;
    uint32 public currentRootIndex = 0;
    uint32 public nextIndex = 0;  // 下一个可用的叶子索引
}
```

### 3.3.2 初始化

```solidity
constructor(uint32 _levels, IHasher _hasher) {
    require(_levels > 0, "_levels should be greater than zero");
    require(_levels < 32, "_levels should be less than 32");
    levels = _levels;
    hasher = _hasher;

    // 初始化每层的 filledSubtrees 为对应的零值
    for (uint32 i = 0; i < _levels; i++) {
        filledSubtrees[i] = zeros(i);
    }

    // 初始化第一个 root 为树的零值根
    roots[0] = zeros(_levels - 1);
}
```

### 3.3.3 零值预计算

`zeros(i)` 函数返回第 i 层的零值。这些值是在部署前预计算好的：

```solidity
function zeros(uint256 i) public pure returns (bytes32) {
    if (i == 0) return bytes32(0x2fe54c60d3acabf3343a35b6eba15db4821b340f76e741e2249685ed4899af6c);
    else if (i == 1) return bytes32(0x256a6135777eee2fd26f54b8b7037a25439d5235caee224154186d2b8a52e31d);
    // ... 更多预计算值
    else revert("Index out of bounds");
}
```

**零值是如何计算的？**

```
zeros[0] = ZERO_VALUE = keccak256("tornado") % FIELD_SIZE
zeros[1] = MiMC(zeros[0], zeros[0])
zeros[2] = MiMC(zeros[1], zeros[1])
...
zeros[i] = MiMC(zeros[i-1], zeros[i-1])
```

### 3.3.4 插入新叶子

```solidity
function _insert(bytes32 _leaf) internal returns (uint32 index) {
    uint32 _nextIndex = nextIndex;
    require(_nextIndex != uint32(2)**levels, "Merkle tree is full");

    uint32 currentIndex = _nextIndex;
    bytes32 currentLevelHash = _leaf;
    bytes32 left;
    bytes32 right;

    // 从叶子层向上计算到根
    for (uint32 i = 0; i < levels; i++) {
        if (currentIndex % 2 == 0) {
            // 新节点在左边
            left = currentLevelHash;
            right = zeros(i);
            filledSubtrees[i] = currentLevelHash;  // 更新填充子树
        } else {
            // 新节点在右边
            left = filledSubtrees[i];
            right = currentLevelHash;
        }
        // 计算父节点
        currentLevelHash = hashLeftRight(hasher, left, right);
        currentIndex /= 2;
    }

    // 更新 root 历史
    uint32 newRootIndex = (currentRootIndex + 1) % ROOT_HISTORY_SIZE;
    currentRootIndex = newRootIndex;
    roots[newRootIndex] = currentLevelHash;
    nextIndex = _nextIndex + 1;

    return _nextIndex;
}
```

**插入过程图解**：

```
初始状态（空树，depth=3）：
            Z3
           /  \
          Z2   Z2
         / \   / \
        Z1 Z1 Z1 Z1
        /\ /\ /\ /\
       0 0 0 0 0 0 0 0   (所有位置都是 zeros[0])

插入第一个叶子 L1（index=0）：
            R1
           /  \
          H1   Z2
         / \   / \
        L1 Z1 Z1 Z1
        /\ /\ /\ /\
       L1 0 0 0 0 0 0 0

其中：H1 = MiMC(L1, Z1)
     R1 = MiMC(H1, Z2)

插入第二个叶子 L2（index=1）：
            R2
           /  \
          H2   Z2
         / \   / \
        H0 Z1 Z1 Z1
        /\ /\ /\ /\
       L1 L2 0 0 0 0 0 0

其中：H0 = MiMC(L1, L2)
     H2 = MiMC(H0, Z1)
     R2 = MiMC(H2, Z2)
```

### 3.3.5 Root 验证

```solidity
function isKnownRoot(bytes32 _root) public view returns (bool) {
    if (_root == 0) {
        return false;
    }
    uint32 _currentRootIndex = currentRootIndex;
    uint32 i = _currentRootIndex;

    // 遍历历史记录查找 root
    do {
        if (_root == roots[i]) {
            return true;
        }
        if (i == 0) {
            i = ROOT_HISTORY_SIZE;
        }
        i--;
    } while (i != _currentRootIndex);

    return false;
}
```

## 3.4 MiMC 哈希函数

### 3.4.1 为什么选择 MiMC？

在 ZK-SNARK 电路中，哈希函数的选择非常关键：

| 哈希函数 | 电路约束数 | 适用性 |
|----------|------------|--------|
| SHA-256 | 数千 | 不适合（太贵） |
| Keccak | 数千 | 不适合（太贵） |
| Pedersen | 数百 | 适合 |
| MiMC | ~200 | 非常适合 |

MiMC（Minimal Multiplicative Complexity）专为 SNARK 优化，每个哈希操作只需要很少的约束。

### 3.4.2 MiMC Sponge 结构

Tornado Cash 使用 MiMC 的 Sponge 结构：

```solidity
interface IHasher {
    function MiMCSponge(uint256 in_xL, uint256 in_xR)
        external pure returns (uint256 xL, uint256 xR);
}
```

**Sponge 架构**：

```
        ┌─────────────────────────────┐
        │         Sponge State        │
        │   ┌─────┐         ┌─────┐   │
Input ──┼──▶│  R  │────────▶│  C  │───┼──▶ Output
        │   └─────┘         └─────┘   │
        │      ↑               ↑      │
        │      └─── MiMC Round ─┘     │
        └─────────────────────────────┘
```

### 3.4.3 hashLeftRight 实现

```solidity
function hashLeftRight(
    IHasher _hasher,
    bytes32 _left,
    bytes32 _right
) public pure returns (bytes32) {
    require(uint256(_left) < FIELD_SIZE, "_left should be inside the field");
    require(uint256(_right) < FIELD_SIZE, "_right should be inside the field");

    uint256 R = uint256(_left);
    uint256 C = 0;

    // 第一轮：吸收 left
    (R, C) = _hasher.MiMCSponge(R, C);
    R = addmod(R, uint256(_right), FIELD_SIZE);

    // 第二轮：吸收 right
    (R, C) = _hasher.MiMCSponge(R, C);

    return bytes32(R);
}
```

## 3.5 Merkle 电路实现

### 3.5.1 merkleTree.circom 分析

```circom
// 计算 MiMC(left, right)
template HashLeftRight() {
    signal input left;
    signal input right;
    signal output hash;

    component hasher = MiMCSponge(2, 1);
    hasher.ins[0] <== left;
    hasher.ins[1] <== right;
    hasher.k <== 0;
    hash <== hasher.outs[0];
}
```

### 3.5.2 DualMux 组件

DualMux 根据路径索引决定左右顺序：

```circom
// 如果 s == 0: 返回 [in[0], in[1]]
// 如果 s == 1: 返回 [in[1], in[0]]
template DualMux() {
    signal input in[2];
    signal input s;
    signal output out[2];

    // 约束 s 只能是 0 或 1
    s * (1 - s) === 0

    // 选择器逻辑
    out[0] <== (in[1] - in[0]) * s + in[0];
    out[1] <== (in[0] - in[1]) * s + in[1];
}
```

### 3.5.3 MerkleTreeChecker 模板

```circom
template MerkleTreeChecker(levels) {
    signal input leaf;
    signal input root;
    signal input pathElements[levels];
    signal input pathIndices[levels];

    component selectors[levels];
    component hashers[levels];

    for (var i = 0; i < levels; i++) {
        selectors[i] = DualMux();
        // 第一层使用 leaf，后续使用上一层的结果
        selectors[i].in[0] <== i == 0 ? leaf : hashers[i - 1].hash;
        selectors[i].in[1] <== pathElements[i];
        selectors[i].s <== pathIndices[i];

        hashers[i] = HashLeftRight();
        hashers[i].left <== selectors[i].out[0];
        hashers[i].right <== selectors[i].out[1];
    }

    // 最终验证：计算出的根必须等于给定的根
    root === hashers[levels - 1].hash;
}
```

**电路验证过程图解**：

```
                    root (公开)
                      │
                      ▼
            ┌─────────────────┐
            │   Hasher[19]    │◀── pathElements[19] (私密)
            └────────┬────────┘
                     │
            ┌────────▼────────┐
            │   Hasher[18]    │◀── pathElements[18] (私密)
            └────────┬────────┘
                     │
                   ...
                     │
            ┌────────▼────────┐
            │    Hasher[0]    │◀── pathElements[0] (私密)
            └────────┬────────┘
                     │
                     ▼
                   leaf (私密)
            = commitment
            = PedersenHash(nullifier + secret)
```

## 3.6 链下 Merkle Tree 管理

### 3.6.1 为什么需要链下管理？

合约只存储：
- 填充子树
- Root 历史

但不存储：
- 完整的树结构
- 每个叶子节点

用户需要自己维护（或从第三方获取）：
- 所有已提交的承诺
- 对应的 Merkle 路径

### 3.6.2 fixed-merkle-tree 库

Tornado Cash 使用 `fixed-merkle-tree` JavaScript 库来管理链下 Merkle Tree：

```javascript
const MerkleTree = require('fixed-merkle-tree');

// 创建树
const tree = new MerkleTree(levels);

// 插入承诺
tree.insert(deposit.commitment);

// 获取 Merkle 路径
const { pathElements, pathIndices } = tree.path(leafIndex);

// 获取当前 root
const root = tree.root();
```

### 3.6.3 从事件重建树

```javascript
// 从 Deposit 事件重建 Merkle Tree
async function buildMerkleTree(tornadoContract) {
    const events = await tornadoContract.getPastEvents('Deposit', {
        fromBlock: 0,
        toBlock: 'latest'
    });

    const tree = new MerkleTree(LEVELS);

    for (const event of events) {
        tree.insert(event.returnValues.commitment);
    }

    return tree;
}
```

## 3.7 本章小结

本章我们详细探讨了 Merkle Tree 在 Tornado Cash 中的应用：

1. **基本概念**：Merkle Tree 的结构和 Merkle 证明的原理
2. **稀疏设计**：固定深度、零值预计算的优势
3. **Root 历史**：为什么需要保存多个 root
4. **合约实现**：_insert、isKnownRoot 等核心函数
5. **MiMC 哈希**：为什么选择 MiMC 以及其 Sponge 结构
6. **电路验证**：merkleTree.circom 如何验证 Merkle 证明
7. **链下管理**：如何从事件重建树并获取 Merkle 路径

Merkle Tree 是 Tornado Cash 实现隐私的关键组件：它允许用户证明自己的承诺在树中，而无需揭示具体是哪一个承诺。结合下一章的密码学原语，我们就能完整理解 Tornado Cash 的技术架构。
