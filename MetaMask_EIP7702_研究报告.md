# MetaMask EIP-7702 Authorization 签名支持调研报告

## 调研时间
2025年11月16日

## 调研问题
MetaMask 是否支持 `account.signAuthorization()` 方法用于 EIP-7702 的 authorization 签名？

---

## 核心结论

⚠️ **重要发现：MetaMask 对 EIP-7702 的支持存在重大限制**

**MetaMask 支持 EIP-7702**，但 `signAuthorization()` 方法**不支持 JSON-RPC 账户**（即浏览器扩展钱包账户）。

---

## 详细说明

### 1. EIP-7702 概述

EIP-7702 是以太坊在 2025年5月7日 Pectra 升级中引入的新特性，允许：
- EOA（外部拥有账户）临时"借用"智能合约钱包的逻辑
- 使 EOA 能够利用账户抽象的好处：
  - 批量交易
  - Gas 赞助
  - 委托功能

### 2. MetaMask 支持情况

#### ✅ 支持的功能
- MetaMask 在 Pectra 升级后已支持 EIP-7702
- MetaMask 部署了官方的 EIP-7702 Delegator 合约
- 地址：`0x63c0c19a282a1b52b07dd5a65b58948a07dae32b` ([Etherscan](https://etherscan.io/address/0x63c0c19a282a1b52b07dd5a65b58948a07dae32b))

#### ❌ 核心限制

**`signAuthorization` 不支持 JSON-RPC 账户**

什么是 JSON-RPC 账户？
- 存储在外部钱包（如 MetaMask 浏览器扩展）中的账户
- 通过 JSON-RPC 接口与 DApp 通信
- 私钥由钱包托管，DApp 无法直接访问

这意味着：
```javascript
// ❌ 这种方式目前无法工作（使用 MetaMask 浏览器扩展账户）
const walletClient = createWalletClient({
  transport: custom(window.ethereum)
});

const authorization = await walletClient.signAuthorization({
  account: jsonRpcAccount, // MetaMask 账户
  contractAddress: delegatorAddress,
  executor: "self"
});
// 会失败：signAuthorization 不支持 JSON-RPC 账户
```

### 3. 可行的替代方案

#### 方案 A：使用嵌入式 EOA（Embedded EOA）

```javascript
// ✅ 使用应用内嵌入的钱包
import { privateKeyToAccount } from 'viem/accounts';

const embeddedAccount = privateKeyToAccount('0x...');

const authorization = await walletClient.signAuthorization({
  account: embeddedAccount,
  contractAddress: delegatorAddress,
  executor: "self"
});
```

#### 方案 B：使用本地账户（Local Account）

```javascript
// ✅ 使用本地私钥账户
import { createWalletClient, http } from 'viem';
import { mainnet } from 'viem/chains';
import { privateKeyToAccount } from 'viem/accounts';

const account = privateKeyToAccount('0x...');

const walletClient = createWalletClient({
  account,
  chain: mainnet,
  transport: http()
});

const authorization = await walletClient.signAuthorization({
  contractAddress: delegatorAddress,
  executor: "self"
});
```

#### 方案 C：MetaMask Delegation Toolkit

MetaMask 正在开发自己的 delegation toolkit，提供：
- 向后兼容性
- 渐进式功能推出
- 避免使用新的交易类型（Type 4）

### 4. 技术实现细节

#### 基本用法（理论上）

```javascript
// 1. 签名授权
const authorization = await walletClient.signAuthorization({
  account,
  contractAddress: '0x63c0c19a282a1b52b07dd5a65b58948a07dae32b', // MetaMask Delegator
  executor: "self", // 执行者
});

// 2. 在交易中使用授权
const hash = await walletClient.sendTransaction({
  authorizationList: [authorization],
  data: '0x', // 可以是任意交易数据
  to: zeroAddress,
});
```

#### 参数说明

- **account**: 签署授权的 EOA 账户（必须是 Local Account）
- **contractAddress**: EIP-7702 delegator 合约地址
- **executor**: 执行者类型
  - `"self"`: 账户自己执行
  - 其他地址：指定的执行者地址

### 5. 安全考虑

⚠️ **重要安全警告**

签署 EIP-7702 授权等同于**将代码执行控制权交给指定合约**：

- 仅对已知、受信任的合约签署授权
- 恶意合约可以：
  - 转移所有代币
  - 发送所有 ETH
  - 以 EOA 的完全权限执行任何操作

MetaMask 的安全措施：
- 实施了白名单机制
- 默认仅允许授权官方 Delegator 合约
- 防止 DApp 注入自定义地址

### 6. 行业现状

#### 支持 EIP-7702 的钱包
- ✅ MetaMask（有限制）
- ✅ Ambire Wallet
- ✅ 其他主要钱包正在探索实现

#### 当前状态
- EIP-7702 已在 2025年5月7日主网激活
- 钱包提供商正在探索自定义实现
- 完整的浏览器钱包支持仍在开发中

---

## 结论与建议

### 对于 DApp 开发者

1. **当前不能依赖 MetaMask 浏览器扩展签署 EIP-7702 授权**
   - JSON-RPC 账户不支持
   - 需要使用嵌入式钱包或本地账户

2. **可行的实现路径**
   - 方案 1：集成嵌入式钱包（如 Privy、Dynamic 等）
   - 方案 2：等待 MetaMask Delegation Toolkit 的完整发布
   - 方案 3：使用其他完全支持 EIP-7702 的钱包

3. **时间线预期**
   - 完整的浏览器钱包支持可能需要等待
   - 关注 MetaMask 的路线图更新
   - 考虑分阶段实现功能

### 技术限制总结

| 特性 | MetaMask 支持 | 备注 |
|------|--------------|------|
| EIP-7702 基础支持 | ✅ 是 | Pectra 升级后 |
| signAuthorization (Local Account) | ✅ 是 | 需要直接访问私钥 |
| signAuthorization (JSON-RPC) | ❌ 否 | 浏览器扩展账户不支持 |
| Delegation Toolkit | 🚧 开发中 | 自定义实现方案 |
| authorizationList 交易 | ✅ 是 | 可以发送 Type 4 交易 |

---

## 参考资料

1. [MetaMask EIP-7702 Quickstart](https://docs.metamask.io/delegation-toolkit/development/get-started/smart-account-quickstart/eip7702/)
2. [Viem signAuthorization 文档](https://viem.sh/docs/eip7702/signAuthorization)
3. [Alchemy: EIP-7702 对 MetaMask 的影响](https://www.alchemy.com/blog/eip-7702-metamask-and-wallets)
4. [Etherscan: EIP-7702 智能账户指南](https://info.etherscan.com/what-you-need-to-know-about-eip-7702-smart-account/)
5. [MetaMask 官方 Delegator 合约](https://etherscan.io/address/0x63c0c19a282a1b52b07dd5a65b58948a07dae32b)

---

## 更新记录

- 2025-11-16: 初始调研报告
