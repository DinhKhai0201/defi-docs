# Hướng Dẫn Xây Dựng Hệ Thống DeFi - Phần 3: Testing, Deployment & Integration

## 11. Gas Optimization Techniques

### 11.1 Storage Optimization

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

/**
 * @title GasOptimizedContract
 * @dev Các techniques để optimize gas
 */
contract GasOptimizedContract {
    
    // ✅ GOOD: Pack variables trong 1 slot (32 bytes)
    struct PackedData {
        uint128 value1;     // 16 bytes
        uint64 timestamp;   // 8 bytes
        uint32 count;       // 4 bytes
        uint16 id;          // 2 bytes
        bool isActive;      // 1 byte
        // Total: 31 bytes - fits in 1 slot
    }
    
    // ❌ BAD: Không pack
    struct UnpackedData {
        bool isActive;      // 32 bytes wasted
        uint256 value1;     // 32 bytes
        uint256 timestamp;  // 32 bytes
        // Total: 96 bytes - 3 slots
    }
    
    // ✅ GOOD: Use immutable cho deploy-time constants
    address public immutable owner;
    uint256 public immutable creationTime;
    
    // ✅ GOOD: Use constant cho compile-time constants
    uint256 public constant MAX_SUPPLY = 1_000_000 * 1e18;
    bytes32 public constant ADMIN_ROLE = keccak256("ADMIN_ROLE");
    
    constructor() {
        owner = msg.sender;
        creationTime = block.timestamp;
    }
    
    // ✅ GOOD: Cache storage reads
    function optimizedLoop(uint256[] memory items) external {
        uint256 length = items.length; // Cache array length
        uint256 total = 0;
        
        for (uint256 i = 0; i < length; ) {
            total += items[i];
            
            unchecked {
                ++i; // Cheaper than i++
            }
        }
    }
    
    // ✅ GOOD: Use calldata cho external functions
    function processData(uint256[] calldata data) external pure returns (uint256) {
        uint256 sum = 0;
        for (uint256 i = 0; i < data.length; ++i) {
            sum += data[i];
        }
        return sum;
    }
    
    // ✅ GOOD: Batch operations
    function batchTransfer(
        address[] calldata recipients,
        uint256[] calldata amounts
    ) external {
        require(recipients.length == amounts.length, "Length mismatch");
        
        uint256 length = recipients.length;
        for (uint256 i = 0; i < length; ) {
            _transfer(msg.sender, recipients[i], amounts[i]);
            
            unchecked { ++i; }
        }
    }
    
    // ✅ GOOD: Use unchecked cho safe arithmetic
    function safeIncrement(uint256 x) internal pure returns (uint256) {
        unchecked {
            return x + 1; // Safe if we know it won't overflow
        }
    }
    
    // ✅ GOOD: Short-circuit evaluations
    function complexCheck(address user, uint256 amount) public view returns (bool) {
        // Cheap check first
        if (amount == 0) return false;
        
        // More expensive checks after
        if (balanceOf(user) < amount) return false;
        if (!isAllowed(user)) return false;
        
        return true;
    }
    
    // ✅ GOOD: Use events instead of storage for logs
    event DataLogged(address indexed user, uint256 value, uint256 timestamp);
    
    function logData(uint256 value) external {
        emit DataLogged(msg.sender, value, block.timestamp);
        // Much cheaper than storing in mapping
    }
    
    // Placeholder functions
    function _transfer(address from, address to, uint256 amount) internal {}
    function balanceOf(address user) public view returns (uint256) { return 0; }
    function isAllowed(address user) public view returns (bool) { return true; }
}
```

### 11.2 Advanced Gas Optimization Patterns

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

library GasOptimizationLibrary {
    
    // ✅ Use bitmap cho multiple boolean flags
    function setBit(uint256 bitmap, uint256 index) internal pure returns (uint256) {
        return bitmap | (1 << index);
    }
    
    function clearBit(uint256 bitmap, uint256 index) internal pure returns (uint256) {
        return bitmap & ~(1 << index);
    }
    
    function getBit(uint256 bitmap, uint256 index) internal pure returns (bool) {
        return (bitmap & (1 << index)) != 0;
    }
    
    // ✅ Efficient array deletion
    function removeFromArray(
        uint256[] storage array,
        uint256 index
    ) internal {
        require(index < array.length, "Index out of bounds");
        
        // Move last element to deleted position
        array[index] = array[array.length - 1];
        array.pop();
    }
}
```

---

## 12. Testing Strategy với Hardhat

### 12.1 Hardhat Configuration

```javascript
// hardhat.config.js
require("@nomicfoundation/hardhat-toolbox");
require("@openzeppelin/hardhat-upgrades");
require("hardhat-gas-reporter");
require("solidity-coverage");
require("hardhat-contract-sizer");

module.exports = {
  solidity: {
    version: "0.8.20",
    settings: {
      optimizer: {
        enabled: true,
        runs: 200
      },
      viaIR: true // Enable IR-based optimizer
    }
  },
  networks: {
    hardhat: {
      forking: {
        url: process.env.MAINNET_RPC_URL,
        blockNumber: 18000000
      },
      accounts: {
        mnemonic: process.env.MNEMONIC,
        count: 10
      }
    },
    sepolia: {
      url: process.env.SEPOLIA_RPC_URL,
      accounts: [process.env.PRIVATE_KEY],
      chainId: 11155111
    },
    mainnet: {
      url: process.env.MAINNET_RPC_URL,
      accounts: [process.env.PRIVATE_KEY],
      chainId: 1
    }
  },
  gasReporter: {
    enabled: true,
    currency: "USD",
    coinmarketcap: process.env.COINMARKETCAP_API_KEY
  },
  etherscan: {
    apiKey: process.env.ETHERSCAN_API_KEY
  },
  contractSizer: {
    alphaSort: true,
    runOnCompile: true,
    disambiguatePaths: false
  }
};
```

### 12.2 Comprehensive Test Suite

```javascript
// test/LendingPool.test.js
const { expect } = require("chai");
const { ethers, upgrades } = require("hardhat");
const { time, loadFixture } = require("@nomicfoundation/hardhat-network-helpers");

describe("LendingPool", function () {
  
  // Fixture để setup test environment
  async function deployLendingPoolFixture() {
    const [owner, user1, user2, liquidator] = await ethers.getSigners();
    
    // Deploy mock tokens
    const MockERC20 = await ethers.getContractFactory("MockERC20");
    const underlying = await MockERC20.deploy("Underlying Token", "UT", ethers.parseEther("1000000"));
    const collateral = await MockERC20.deploy("Collateral Token", "CT", ethers.parseEther("1000000"));
    
    // Deploy price oracle
    const PriceOracle = await ethers.getContractFactory("PriceOracle");
    const oracle = await PriceOracle.deploy();
    
    // Deploy interest rate model
    const InterestRateModel = await ethers.getContractFactory("InterestRateModel");
    const rateModel = await InterestRateModel.deploy();
    
    // Deploy lending pool
    const LendingPool = await ethers.getContractFactory("LendingPool");
    const pool = await upgrades.deployProxy(
      LendingPool,
      [underlying.target, rateModel.target, "Pool Token", "PT"],
      { initializer: "initialize" }
    );
    
    // Setup oracle prices
    await oracle.setPrice(underlying.target, ethers.parseEther("1")); // $1
    await oracle.setPrice(collateral.target, ethers.parseEther("2000")); // $2000
    
    // Distribute tokens
    await underlying.transfer(user1.address, ethers.parseEther("10000"));
    await underlying.transfer(user2.address, ethers.parseEther("10000"));
    await collateral.transfer(user1.address, ethers.parseEther("100"));
    
    return { pool, underlying, collateral, oracle, rateModel, owner, user1, user2, liquidator };
  }
  
  describe("Deployment", function () {
    it("Should set correct initial values", async function () {
      const { pool, underlying, rateModel } = await loadFixture(deployLendingPoolFixture);
      
      expect(await pool.underlying()).to.equal(underlying.target);
      expect(await pool.interestRateModel()).to.equal(rateModel.target);
      expect(await pool.totalBorrows()).to.equal(0);
    });
  });
  
  describe("Supply", function () {
    it("Should allow users to supply tokens", async function () {
      const { pool, underlying, user1 } = await loadFixture(deployLendingPoolFixture);
      
      const supplyAmount = ethers.parseEther("1000");
      
      await underlying.connect(user1).approve(pool.target, supplyAmount);
      
      await expect(pool.connect(user1).supply(supplyAmount))
        .to.emit(pool, "Supply")
        .withArgs(user1.address, supplyAmount, supplyAmount);
      
      expect(await pool.balanceOf(user1.address)).to.equal(supplyAmount);
    });
    
    it("Should reject supply of 0 tokens", async function () {
      const { pool, user1 } = await loadFixture(deployLendingPoolFixture);
      
      await expect(pool.connect(user1).supply(0))
        .to.be.revertedWith("Cannot supply 0");
    });
    
    it("Should calculate correct shares for multiple suppliers", async function () {
      const { pool, underlying, user1, user2 } = await loadFixture(deployLendingPoolFixture);
      
      // User1 supplies first
      await underlying.connect(user1).approve(pool.target, ethers.parseEther("1000"));
      await pool.connect(user1).supply(ethers.parseEther("1000"));
      
      // Simulate interest accrual
      await time.increase(365 * 24 * 60 * 60); // 1 year
      await pool.accrueInterest();
      
      // User2 supplies
      await underlying.connect(user2).approve(pool.target, ethers.parseEther("1000"));
      await pool.connect(user2).supply(ethers.parseEther("1000"));
      
      // User2 should get fewer shares due to accrued interest
      expect(await pool.balanceOf(user2.address)).to.be.lt(await pool.balanceOf(user1.address));
    });
  });
  
  describe("Borrow", function () {
    beforeEach(async function () {
      const { pool, underlying, user1 } = await loadFixture(deployLendingPoolFixture);
      
      // Setup: User1 supplies liquidity
      await underlying.connect(user1).approve(pool.target, ethers.parseEther("10000"));
      await pool.connect(user1).supply(ethers.parseEther("10000"));
    });
    
    it("Should allow borrowing with sufficient collateral", async function () {
      const { pool, collateral, user2 } = await loadFixture(deployLendingPoolFixture);
      
      // Deposit collateral
      await collateral.connect(user2).approve(pool.target, ethers.parseEther("1"));
      await pool.connect(user2).depositCollateral(collateral.target, ethers.parseEther("1"));
      
      // Borrow
      const borrowAmount = ethers.parseEther("1000");
      await expect(pool.connect(user2).borrow(borrowAmount))
        .to.emit(pool, "Borrow")
        .withArgs(user2.address, borrowAmount);
      
      expect(await pool.totalBorrows()).to.equal(borrowAmount);
    });
    
    it("Should reject borrowing without collateral", async function () {
      const { pool, user2 } = await loadFixture(deployLendingPoolFixture);
      
      await expect(pool.connect(user2).borrow(ethers.parseEther("1000")))
        .to.be.revertedWith("Borrow not allowed");
    });
    
    it("Should accrue interest on borrows", async function () {
      const { pool, collateral, underlying, user2 } = await loadFixture(deployLendingPoolFixture);
      
      // Setup borrow
      await collateral.connect(user2).approve(pool.target, ethers.parseEther("1"));
      await pool.connect(user2).depositCollateral(collateral.target, ethers.parseEther("1"));
      await pool.connect(user2).borrow(ethers.parseEther("1000"));
      
      const borrowBefore = await pool.borrowBalanceCurrent(user2.address);
      
      // Advance time
      await time.increase(365 * 24 * 60 * 60); // 1 year
      
      const borrowAfter = await pool.borrowBalanceCurrent(user2.address);
      
      expect(borrowAfter).to.be.gt(borrowBefore);
    });
  });
  
  describe("Liquidation", function () {
    it("Should liquidate undercollateralized positions", async function () {
      const { pool, underlying, collateral, oracle, user1, user2, liquidator } 
        = await loadFixture(deployLendingPoolFixture);
      
      // Setup
      await underlying.connect(user1).approve(pool.target, ethers.parseEther("10000"));
      await pool.connect(user1).supply(ethers.parseEther("10000"));
      
      await collateral.connect(user2).approve(pool.target, ethers.parseEther("1"));
      await pool.connect(user2).depositCollateral(collateral.target, ethers.parseEther("1"));
      await pool.connect(user2).borrow(ethers.parseEther("1500"));
      
      // Crash collateral price
      await oracle.setPrice(collateral.target, ethers.parseEther("1000")); // $1000
      
      // Liquidate
      await underlying.connect(liquidator).approve(pool.target, ethers.parseEther("750"));
      
      await expect(
        pool.connect(liquidator).liquidateBorrow(
          user2.address,
          ethers.parseEther("750"),
          collateral.target
        )
      ).to.emit(pool, "LiquidateBorrow");
      
      // Check liquidator received collateral
      const collateralBalance = await pool.userCollateral(liquidator.address, collateral.target);
      expect(collateralBalance).to.be.gt(0);
    });
    
    it("Should not liquidate healthy positions", async function () {
      const { pool, underlying, collateral, user1, user2, liquidator } 
        = await loadFixture(deployLendingPoolFixture);
      
      // Setup healthy position
      await underlying.connect(user1).approve(pool.target, ethers.parseEther("10000"));
      await pool.connect(user1).supply(ethers.parseEther("10000"));
      
      await collateral.connect(user2).approve(pool.target, ethers.parseEther("2"));
      await pool.connect(user2).depositCollateral(collateral.target, ethers.parseEther("2"));
      await pool.connect(user2).borrow(ethers.parseEther("1000"));
      
      // Try to liquidate
      await underlying.connect(liquidator).approve(pool.target, ethers.parseEther("500"));
      
      await expect(
        pool.connect(liquidator).liquidateBorrow(
          user2.address,
          ethers.parseEther("500"),
          collateral.target
        )
      ).to.be.revertedWith("Account not underwater");
    });
  });
  
  describe("Interest Rate Model", function () {
    it("Should increase rates with higher utilization", async function () {
      const { pool, underlying, collateral, user1, user2 } 
        = await loadFixture(deployLendingPoolFixture);
      
      // Supply liquidity
      await underlying.connect(user1).approve(pool.target, ethers.parseEther("10000"));
      await pool.connect(user1).supply(ethers.parseEther("10000"));
      
      // Get initial rate
      const initialRate = await pool.getBorrowRate();
      
      // Borrow to increase utilization
      await collateral.connect(user2).approve(pool.target, ethers.parseEther("5"));
      await pool.connect(user2).depositCollateral(collateral.target, ethers.parseEther("5"));
      await pool.connect(user2).borrow(ethers.parseEther("8000")); // 80% utilization
      
      const highRate = await pool.getBorrowRate();
      
      expect(highRate).to.be.gt(initialRate);
    });
  });
  
  describe("Gas Optimization", function () {
    it("Should efficiently handle batch operations", async function () {
      const { pool, underlying, user1 } = await loadFixture(deployLendingPoolFixture);
      
      // Test gas usage
      await underlying.connect(user1).approve(pool.target, ethers.parseEther("10000"));
      
      const tx = await pool.connect(user1).supply(ethers.parseEther("1000"));
      const receipt = await tx.wait();
      
      console.log("Gas used for supply:", receipt.gasUsed.toString());
      
      // Gas should be reasonable (adjust threshold based on your requirements)
      expect(receipt.gasUsed).to.be.lt(200000);
    });
  });
  
  describe("Edge Cases", function () {
    it("Should handle dust amounts correctly", async function () {
      const { pool, underlying, user1 } = await loadFixture(deployLendingPoolFixture);
      
      const dustAmount = 1; // 1 wei
      
      await underlying.connect(user1).approve(pool.target, dustAmount);
      await pool.connect(user1).supply(dustAmount);
      
      expect(await pool.balanceOf(user1.address)).to.be.gte(dustAmount);
    });
    
    it("Should handle max uint256 values safely", async function () {
      const { pool, underlying, user1 } = await loadFixture(deployLendingPoolFixture);
      
      const maxApproval = ethers.MaxUint256;
      await underlying.connect(user1).approve(pool.target, maxApproval);
      
      // Should not overflow
      await expect(pool.connect(user1).supply(ethers.parseEther("1000")))
        .to.not.be.reverted;
    });
  });
  
  describe("Upgrade", function () {
    it("Should upgrade contract correctly", async function () {
      const { pool } = await loadFixture(deployLendingPoolFixture);
      
      const LendingPoolV2 = await ethers.getContractFactory("LendingPoolV2");
      const upgraded = await upgrades.upgradeProxy(pool.target, LendingPoolV2);
      
      // Check state preserved
      expect(await upgraded.totalBorrows()).to.equal(await pool.totalBorrows());
    });
  });
});
```

### 12.3 Integration Tests

```javascript
// test/integration/DeFiSystem.test.js
const { expect } = require("chai");
const { ethers } = require("hardhat");

describe("DeFi System Integration", function () {
  
  it("Should handle complete user journey", async function () {
    const [user] = await ethers.getSigners();
    
    // 1. User gets governance tokens
    const govToken = await ethers.getContractAt("GovernanceToken", GOV_TOKEN_ADDRESS);
    
    // 2. User stakes tokens
    const staking = await ethers.getContractAt("StakingPool", STAKING_ADDRESS);
    await govToken.approve(staking.target, ethers.parseEther("1000"));
    await staking.stake(ethers.parseEther("1000"), 0);
    
    // 3. User provides liquidity to AMM
    const amm = await ethers.getContractAt("ConstantProductAMM", AMM_ADDRESS);
    // ... add liquidity
    
    // 4. User farms with LP tokens
    const farm = await ethers.getContractAt("YieldFarm", FARM_ADDRESS);
    // ... deposit LP tokens
    
    // 5. User borrows against collateral
    const lendingPool = await ethers.getContractAt("LendingPool", POOL_ADDRESS);
    // ... borrow
    
    // 6. User votes on governance
    const governor = await ethers.getContractAt("Governor", GOVERNOR_ADDRESS);
    // ... vote
    
    // Verify all operations succeeded
  });
  
  it("Should handle flash loan attack prevention", async function () {
    // Test với price manipulation scenario
    // Verify circuit breakers activate
  });
  
  it("Should maintain system solvency under stress", async function () {
    // Simulate market crash
    // Verify liquidations work
    // Verify protocol remains solvent
  });
});
```

---

## 13. Frontend Integration với React & Ethers.js

### 13.1 Web3 Context Provider

```typescript
// src/contexts/Web3Context.tsx
import React, { createContext, useContext, useState, useEffect } from 'react';
import { ethers, BrowserProvider, Contract } from 'ethers';

interface Web3ContextType {
  provider: BrowserProvider | null;
  signer: ethers.Signer | null;
  account: string | null;
  chainId: number | null;
  connect: () => Promise<void>;
  disconnect: () => void;
  isConnected: boolean;
}

const Web3Context = createContext<Web3ContextType | undefined>(undefined);

export function Web3Provider({ children }: { children: React.ReactNode }) {
  const [provider, setProvider] = useState<BrowserProvider | null>(null);
  const [signer, setSigner] = useState<ethers.Signer | null>(null);
  const [account, setAccount] = useState<string | null>(null);
  const [chainId, setChainId] = useState<number | null>(null);

  const connect = async () => {
    if (!window.ethereum) {
      alert('Please install MetaMask!');
      return;
    }

    try {
      const web3Provider = new ethers.BrowserProvider(window.ethereum);
      const accounts = await web3Provider.send('eth_requestAccounts', []);
      const web3Signer = await web3Provider.getSigner();
      const network = await web3Provider.getNetwork();

      setProvider(web3Provider);
      setSigner(web3Signer);
      setAccount(accounts[0]);
      setChainId(Number(network.chainId));
    } catch (error) {
      console.error('Failed to connect:', error);
    }
  };

  const disconnect = () => {
    setProvider(null);
    setSigner(null);
    setAccount(null);
    setChainId(null);
  };

  // Listen for account changes
  useEffect(() => {
    if (!window.ethereum) return;

    const handleAccountsChanged = (accounts: string[]) => {
      if (accounts.length === 0) {
        disconnect();
      } else {
        setAccount(accounts[0]);
      }
    };

    const handleChainChanged = (chainId: string) => {
      setChainId(parseInt(chainId, 16));
      window.location.reload();
    };

    window.ethereum.on('accountsChanged', handleAccountsChanged);
    window.ethereum.on('chainChanged', handleChainChanged);

    return () => {
      window.ethereum.removeListener('accountsChanged', handleAccountsChanged);
      window.ethereum.removeListener('chainChanged', handleChainChanged);
    };
  }, []);

  return (
    <Web3Context.Provider
      value={{
        provider,
        signer,
        account,
        chainId,
        connect,
        disconnect,
        isConnected: !!account,
      }}
    >
      {children}
    </Web3Context.Provider>
  );
}

export function useWeb3() {
  const context = useContext(Web3Context);
  if (!context) {
    throw new Error('useWeb3 must be used within Web3Provider');
  }
  return context;
}
```

### 13.2 Contract Hooks

```typescript
// src/hooks/useContract.ts
import { useMemo } from 'react';
import { Contract } from 'ethers';
import { useWeb3 } from '../contexts/Web3Context';

// Import ABIs
import LendingPoolABI from '../abis/LendingPool.json';
import AMMcontractABI from '../abis/ConstantProductAMM.json';
import GovernorABI from '../abis/Governor.json';

const CONTRACT_ADDRESSES = {
  LENDING_POOL: '0x...',
  AMM: '0x...',
  GOVERNOR: '0x...',
  // Add all contract addresses
};

export function useContract(
  contractName: keyof typeof CONTRACT_ADDRESSES,
  abi: any
) {
  const { signer, provider } = useWeb3();

  return useMemo(() => {
    if (!provider) return null;

    const address = CONTRACT_ADDRESSES[contractName];
    const signerOrProvider = signer || provider;

    return new Contract(address, abi, signerOrProvider);
  }, [contractName, abi, signer, provider]);
}

// Specific contract hooks
export function useLendingPool() {
  return useContract('LENDING_POOL', LendingPoolABI);
}

export function useAMM() {
  return useContract('AMM', AMMcontractABI);
}

export function useGovernor() {
  return useContract('GOVERNOR', GovernorABI);
}
```

### 13.3 Lending Pool Component

```typescript
// src/components/LendingPool.tsx
import React, { useState, useEffect } from 'react';
import { ethers } from 'ethers';
import { useLendingPool } from '../hooks/useContract';
import { useWeb3 } from '../contexts/Web3Context';

export function LendingPoolComponent() {
  const { account } = useWeb3();
  const lendingPool = useLendingPool();
  
  const [supplyAmount, setSupplyAmount] = useState('');
  const [borrowAmount, setBorrowAmount] = useState('');
  const [userBalance, setUserBalance] = useState('0');
  const [borrowBalance, setBorrowBalance] = useState('0');
  const [loading, setLoading] = useState(false);

  // Load user data
  useEffect(() => {
    if (!lendingPool || !account) return;

    async function loadData() {
      try {
        const balance = await lendingPool.balanceOf(account);
        setUserBalance(ethers.formatEther(balance));

        const borrow = await lendingPool.borrowBalanceCurrent(account);
        setBorrowBalance(ethers.formatEther(borrow));
      } catch (error) {
        console.error('Failed to load data:', error);
      }
    }

    loadData();
    
    // Poll every 10 seconds
    const interval = setInterval(loadData, 10000);
    return () => clearInterval(interval);
  }, [lendingPool, account]);

  // Supply tokens
  const handleSupply = async () => {
    if (!lendingPool || !supplyAmount) return;

    setLoading(true);
    try {
      const amount = ethers.parseEther(supplyAmount);
      
      // Approve first
      const underlying = await lendingPool.underlying();
      const token = new ethers.Contract(
        underlying,
        ['function approve(address,uint256) returns(bool)'],
        lendingPool.runner
      );
      
      const approveTx = await token.approve(lendingPool.target, amount);
      await approveTx.wait();

      // Supply
      const tx = await lendingPool.supply(amount);
      await tx.wait();

      alert('Supply successful!');
      setSupplyAmount('');
    } catch (error: any) {
      console.error('Supply failed:', error);
      alert(`Supply failed: ${error.message}`);
    } finally {
      setLoading(false);
    }
  };

  // Borrow tokens
  const handleBorrow = async () => {
    if (!lendingPool || !borrowAmount) return;

    setLoading(true);
    try {
      const amount = ethers.parseEther(borrowAmount);
      const tx = await lendingPool.borrow(amount);
      await tx.wait();

      alert('Borrow successful!');
      setBorrowAmount('');
    } catch (error: any) {
      console.error('Borrow failed:', error);
      alert(`Borrow failed: ${error.message}`);
    } finally {
      setLoading(false);
    }
  };

  return (
    <div className="lending-pool">
      <h2>Lending Pool</h2>
      
      <div className="stats">
        <div>
          <label>Your Supply Balance:</label>
          <span>{userBalance} tokens</span>
        </div>
        <div>
          <label>Your Borrow Balance:</label>
          <span>{borrowBalance} tokens</span>
        </div>
      </div>

      <div className="supply-section">
        <h3>Supply</h3>
        <input
          type="number"
          value={supplyAmount}
          onChange={(e) => setSupplyAmount(e.target.value)}
          placeholder="Amount to supply"
          disabled={loading}
        />
        <button onClick={handleSupply} disabled={loading || !supplyAmount}>
          {loading ? 'Processing...' : 'Supply'}
        </button>
      </div>

      <div className="borrow-section">
        <h3>Borrow</h3>
        <input
          type="number"
          value={borrowAmount}
          onChange={(e) => setBorrowAmount(e.target.value)}
          placeholder="Amount to borrow"
          disabled={loading}
        />
        <button onClick={handleBorrow} disabled={loading || !borrowAmount}>
          {loading ? 'Processing...' : 'Borrow'}
        </button>
      </div>
    </div>
  );
}
```

### 13.4 Transaction Helper

```typescript
// src/utils/transactions.ts
import { ethers } from 'ethers';

export async function executeTransaction(
  contract: ethers.Contract,
  method: string,
  args: any[],
  options: {
    onSubmit?: () => void;
    onSuccess?: (receipt: ethers.TransactionReceipt) => void;
    onError?: (error: Error) => void;
  } = {}
) {
  try {
    // Estimate gas
    const estimatedGas = await contract[method].estimateGas(...args);
    const gasLimit = (estimatedGas * 120n) / 100n; // Add 20% buffer

    // Submit transaction
    const tx = await contract[method](...args, { gasLimit });
    options.onSubmit?.();

    // Wait for confirmation
    const receipt = await tx.wait();
    
    if (receipt.status === 1) {
      options.onSuccess?.(receipt);
      return receipt;
    } else {
      throw new Error('Transaction failed');
    }
  } catch (error: any) {
    console.error('Transaction error:', error);
    options.onError?.(error);
    throw error;
  }
}

// Parse error messages
export function parseError(error: any): string {
  if (error.reason) return error.reason;
  if (error.message) return error.message;
  return 'Transaction failed';
}

// Format numbers
export function formatAmount(amount: string, decimals: number = 18): string {
  return ethers.formatUnits(amount, decimals);
}

export function parseAmount(amount: string, decimals: number = 18): bigint {
  return ethers.parseUnits(amount, decimals);
}
```

---

## 14. Deployment Script

### 14.1 Deployment với Hardhat

```javascript
// scripts/deploy.js
const { ethers, upgrades } = require("hardhat");
const fs = require("fs");

async function main() {
  console.log("Starting DeFi Protocol Deployment...");
  
  const [deployer] = await ethers.getSigners();
  console.log("Deploying with account:", deployer.address);
  console.log("Account balance:", ethers.formatEther(await ethers.provider.getBalance(deployer.address)));

  const deployments = {};

  // 1. Deploy Governance Token
  console.log("\n1. Deploying Governance Token...");
  const GovernanceToken = await ethers.getContractFactory("GovernanceToken");
  const govToken = await GovernanceToken.deploy();
  await govToken.waitForDeployment();
  deployments.governanceToken = govToken.target;
  console.log("Governance Token deployed to:", govToken.target);

  // 2. Deploy Price Oracle
  console.log("\n2. Deploying Price Oracle...");
  const PriceOracle = await ethers.getContractFactory("PriceOracle");
  const oracle = await PriceOracle.deploy();
  await oracle.waitForDeployment();
  deployments.oracle = oracle.target;
  console.log("Price Oracle deployed to:", oracle.target);

  // 3. Deploy Interest Rate Model
  console.log("\n3. Deploying Interest Rate Model...");
  const InterestRateModel = await ethers.getContractFactory("InterestRateModel");
  const rateModel = await InterestRateModel.deploy();
  await rateModel.waitForDeployment();
  deployments.interestRateModel = rateModel.target;
  console.log("Interest Rate Model deployed to:", rateModel.target);

  // 4. Deploy Lending Pool (Upgradeable)
  console.log("\n4. Deploying Lending Pool...");
  const LendingPool = await ethers.getContractFactory("LendingPool");
  const lendingPool = await upgrades.deployProxy(
    LendingPool,
    [UNDERLYING_TOKEN, rateModel.target, "Pool Token", "PT"],
    { initializer: "initialize" }
  );
  await lendingPool.waitForDeployment();
  deployments.lendingPool = lendingPool.target;
  console.log("Lending Pool deployed to:", lendingPool.target);

  // 5. Deploy AMM
  console.log("\n5. Deploying AMM...");
  const AMM = await ethers.getContractFactory("ConstantProductAMM");
  const amm = await AMM.deploy(TOKEN0, TOKEN1);
  await amm.waitForDeployment();
  deployments.amm = amm.target;
  console.log("AMM deployed to:", amm.target);

  // 6. Deploy Yield Farm
  console.log("\n6. Deploying Yield Farm...");
  const YieldFarm = await ethers.getContractFactory("YieldFarm");
  const farm = await YieldFarm.deploy(
    govToken.target,
    ethers.parseEther("10"), // 10 tokens per block
    await ethers.provider.getBlockNumber()
  );
  await farm.waitForDeployment();
  deployments.yieldFarm = farm.target;
  console.log("Yield Farm deployed to:", farm.target);

  // 7. Deploy Governor
  console.log("\n7. Deploying Governor...");
  const Governor = await ethers.getContractFactory("Governor");
  const governor = await Governor.deploy(govToken.target, TIMELOCK_ADDRESS);
  await governor.waitForDeployment();
  deployments.governor = governor.target;
  console.log("Governor deployed to:", governor.target);

  // 8. Setup Roles
  console.log("\n8. Setting up roles...");
  await govToken.grantRole(await govToken.MINTER_ROLE(), farm.target);
  console.log("Granted MINTER_ROLE to Yield Farm");

  // 9. Configure Oracle
  console.log("\n9. Configuring Oracle...");
  // Add Chainlink price feeds
  // await oracle.setPriceFeed(TOKEN0, CHAINLINK_FEED0, HEARTBEAT);
  
  // 10. Save Deployments
  const deploymentsFile = `deployments-${network.name}.json`;
  fs.writeFileSync(
    deploymentsFile,
    JSON.stringify(deployments, null, 2)
  );
  console.log(`\nDeployments saved to ${deploymentsFile}`);

  // 11. Verify contracts on Etherscan
  if (network.name !== "hardhat" && network.name !== "localhost") {
    console.log("\n11. Waiting before verification...");
    await new Promise(resolve => setTimeout(resolve, 60000)); // Wait 1 minute

    console.log("Verifying contracts...");
    await hre.run("verify:verify", {
      address: govToken.target,
      constructorArguments: [],
    });
    // Verify other contracts...
  }

  console.log("\n✅ Deployment Complete!");
}

main()
  .then(() => process.exit(0))
  .catch((error) => {
    console.error(error);
    process.exit(1);
  });
```

---

## 15. Security Audit Checklist

### 15.1 Pre-Audit Checklist

```markdown
# DeFi Protocol Security Audit Checklist

## Smart Contract Security

### Access Control
- [ ] All admin functions protected with appropriate modifiers
- [ ] Role-based access control implemented correctly
- [ ] Ownership transfer mechanism secure
- [ ] No hard-coded addresses except constants

### Reentrancy
- [ ] ReentrancyGuard used on all external functions
- [ ] Checks-Effects-Interactions pattern followed
- [ ] No external calls before state updates
- [ ] Cross-contract reentrancy considered

### Integer Overflow/Underflow
- [ ] Using Solidity 0.8+ with built-in checks
- [ ] Unchecked blocks only where safe
- [ ] All arithmetic operations validated

### Oracle Security
- [ ] Multiple oracle sources used
- [ ] Price staleness checks implemented
- [ ] Price deviation limits enforced
- [ ] Circuit breakers for abnormal prices
- [ ] TWAP fallback mechanism

### Flash Loan Protection
- [ ] No reliance on spot prices
- [ ] Time-weighted prices used
- [ ] Transaction ordering considered
- [ ] Economic attack vectors analyzed

### Liquidation
- [ ] Liquidation incentive appropriate
- [ ] Close factor reasonable
- [ ] No liquidation of healthy positions
- [ ] Front-running protection

### Upgrades
- [ ] Storage layout compatibility maintained
- [ ] Initializer protected
- [ ] Upgrade timelock enforced
- [ ] Emergency pause mechanism

### Gas Optimization
- [ ] Storage reads minimized
- [ ] Loops bounded
- [ ] Batch operations supported
- [ ] Events used instead of storage

### Input Validation
- [ ] All inputs validated
- [ ] Array lengths checked
- [ ] Address zero checks
- [ ] Amount boundaries enforced

## Economic Security

### Tokenomics
- [ ] Emission schedule reasonable
- [ ] Inflation/deflation mechanisms sound
- [ ] Incentive structures aligned

### Collateralization
- [ ] Collateral ratios appropriate
- [ ] Liquidation thresholds safe
- [ ] Multiple collateral types supported

### Interest Rates
- [ ] Rate model tested under extreme conditions
- [ ] Kink point appropriate
- [ ] Reserve factor reasonable

## Testing

- [ ] Unit tests >95% coverage
- [ ] Integration tests comprehensive
- [ ] Fork tests against mainnet
- [ ] Fuzzing tests performed
- [ ] Edge cases covered
- [ ] Gas profiling done

## Documentation

- [ ] NatSpec comments complete
- [ ] Architecture documented
- [ ] Assumptions stated
- [ ] Known issues listed
- [ ] Deployment guide provided
```

---

## Kết Luận

### Các Điểm Quan Trọng Cần Nhớ:

**1. Architecture:**
- Multi-layer design với clear separation
- Upgradeable contracts cho flexibility
- Modular components

**2. Security:**
- Multiple oracle sources với fallback
- Comprehensive access control
- Reentrancy protection everywhere
- Rate limiting và circuit breakers

**3. Economic Design:**
- Sound tokenomics model
- Appropriate collateralization ratios
- Tested interest rate models
- Liquidation mechanisms

**4. Testing:**
- Extensive unit tests
- Integration tests
- Fork testing với mainnet data
- Gas optimization verification

**5. Frontend:**
- Clean Web3 integration
- Error handling
- Transaction status tracking
- User-friendly UI/UX

### Resources để Học Thêm:

- **OpenZeppelin Contracts**: https://docs.openzeppelin.com/contracts/
- **Hardhat Documentation**: https://hardhat.org/docs
- **Ethers.js**: https://docs.ethers.org/
- **Chainlink Docs**: https://docs.chain.link/
- **Uniswap V2/V3**: https://docs.uniswap.org/
- **Compound Protocol**: https://docs.compound.finance/
- **Aave Protocol**: https://docs.aave.com/

### Next Steps:

1. **Deploy lên testnet** (Sepolia)
2. **Extensive testing** với real users
3. **Security audit** từ firm uy tín
4. **Bug bounty program**
5. **Mainnet deployment** với phased rollout
6. **Continuous monitoring** và updates

Document này cung cấp foundation solid cho việc build production-ready DeFi protocol. Nhớ luôn prioritize security và test thoroughly trước khi deploy lên mainnet!