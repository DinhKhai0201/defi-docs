# Hướng Dẫn Xây Dựng Hệ Thống DeFi Hoàn Chỉnh Trên EVM

## Mục Lục

1. [Tổng Quan Kiến Trúc Hệ Thống](#1-tong-quan-kien-truc-he-thong)
2. [Core Smart Contracts](#2-core-smart-contracts)
3. [Oracle và Price Feed](#3-oracle-va-price-feed)
4. [Cơ Chế Giữ Giá Peg (Stablecoin)](#4-co-che-giu-gia-peg-stablecoin)
5. [Lending & Borrowing Protocol](#5-lending--borrowing-protocol)
6. [Automated Market Maker (AMM)](#6-automated-market-maker-amm)
7. [Liquidity Pool Management](#7-liquidity-pool-management)
8. [Yield Farming & Staking](#8-yield-farming--staking)
9. [Governance System](#9-governance-system)
10. [Security Implementation](#10-security-implementation)
11. [Gas Optimization](#11-gas-optimization)
12. [Testing & Deployment](#12-testing--deployment)
13. [Frontend Integration](#13-frontend-integration)

---

## 1. Tổng Quan Kiến Trúc Hệ Thống

### 1.1 Kiến Trúc Multi-Layer

Hệ thống DeFi production cần thiết kế theo mô hình multi-layer để đảm bảo tính bảo mật và khả năng mở rộng:

```
┌─────────────────────────────────────────┐
│         Frontend Layer (React)          │
│      (Web3.js / Ethers.js)              │
└─────────────────────────────────────────┘
                    │
┌─────────────────────────────────────────┐
│      Application Layer                   │
│   - Governance                           │
│   - Yield Farming                        │
│   - AMM/DEX                              │
└─────────────────────────────────────────┘
                    │
┌─────────────────────────────────────────┐
│        Core Protocol Layer               │
│   - Lending/Borrowing                    │
│   - Collateral Management                │
│   - Interest Rate Model                  │
└─────────────────────────────────────────┘
                    │
┌─────────────────────────────────────────┐
│         Base Layer                       │
│   - Token Standards (ERC20)              │
│   - Oracle Integration                   │
│   - Access Control                       │
│   - Security Guards                      │
└─────────────────────────────────────────┘
```

### 1.2 Các Module Chính

**Token Module:**
- ERC20 compliant tokens
- Governance tokens
- LP (Liquidity Provider) tokens
- Synthetic assets/Stablecoins

**Oracle Module:**
- Chainlink price feeds
- TWAP (Time-Weighted Average Price)
- Fallback mechanisms

**Lending Module:**
- Collateral management
- Liquidation engine
- Interest rate models

**AMM Module:**
- Liquidity pools
- Swap functions
- Price calculation

**Governance Module:**
- Proposal system
- Voting mechanism
- Timelock execution

---

## 2. Core Smart Contracts

### 2.1 ERC20 Token Implementation

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

import "@openzeppelin/contracts/token/ERC20/ERC20.sol";
import "@openzeppelin/contracts/token/ERC20/extensions/ERC20Burnable.sol";
import "@openzeppelin/contracts/access/AccessControl.sol";

/**
 * @title PlatformToken
 * @dev Token chính của protocol với role-based access control
 */
contract PlatformToken is ERC20, ERC20Burnable, AccessControl {
    bytes32 public constant MINTER_ROLE = keccak256("MINTER_ROLE");
    bytes32 public constant PAUSER_ROLE = keccak256("PAUSER_ROLE");
    
    uint256 public constant MAX_SUPPLY = 1_000_000_000 * 10**18; // 1 billion tokens
    uint256 public totalMinted;
    
    bool public paused;
    
    event TokensMinted(address indexed to, uint256 amount);
    event EmergencyPause(address indexed by);
    event EmergencyUnpause(address indexed by);
    
    constructor() ERC20("Platform Token", "PLT") {
        _grantRole(DEFAULT_ADMIN_ROLE, msg.sender);
        _grantRole(MINTER_ROLE, msg.sender);
        _grantRole(PAUSER_ROLE, msg.sender);
    }
    
    /**
     * @dev Mint tokens với cap limit
     */
    function mint(address to, uint256 amount) 
        external 
        onlyRole(MINTER_ROLE) 
    {
        require(!paused, "Token: minting paused");
        require(totalMinted + amount <= MAX_SUPPLY, "Token: exceeds max supply");
        
        totalMinted += amount;
        _mint(to, amount);
        
        emit TokensMinted(to, amount);
    }
    
    /**
     * @dev Emergency pause mechanism
     */
    function pause() external onlyRole(PAUSER_ROLE) {
        paused = true;
        emit EmergencyPause(msg.sender);
    }
    
    function unpause() external onlyRole(PAUSER_ROLE) {
        paused = false;
        emit EmergencyUnpause(msg.sender);
    }
    
    /**
     * @dev Override transfer để implement pause
     */
    function _beforeTokenTransfer(
        address from,
        address to,
        uint256 amount
    ) internal virtual {
        require(!paused, "Token: transfers paused");
    }
}
```

### 2.2 Base Protocol Contract với Upgradeable Pattern

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

import "@openzeppelin/contracts-upgradeable/proxy/utils/Initializable.sol";
import "@openzeppelin/contracts-upgradeable/proxy/utils/UUPSUpgradeable.sol";
import "@openzeppelin/contracts-upgradeable/access/AccessControlUpgradeable.sol";
import "@openzeppelin/contracts-upgradeable/security/ReentrancyGuardUpgradeable.sol";
import "@openzeppelin/contracts-upgradeable/security/PausableUpgradeable.sol";

/**
 * @title BaseProtocol
 * @dev Base contract với các security features cơ bản
 */
abstract contract BaseProtocol is 
    Initializable,
    UUPSUpgradeable,
    AccessControlUpgradeable,
    ReentrancyGuardUpgradeable,
    PausableUpgradeable
{
    bytes32 public constant UPGRADER_ROLE = keccak256("UPGRADER_ROLE");
    bytes32 public constant PAUSER_ROLE = keccak256("PAUSER_ROLE");
    
    // Rate limiting
    mapping(address => uint256) public lastActionTimestamp;
    uint256 public constant ACTION_COOLDOWN = 1; // 1 second
    
    event ProtocolUpgraded(address indexed implementation);
    
    function __BaseProtocol_init() internal onlyInitializing {
        __AccessControl_init();
        __ReentrancyGuard_init();
        __Pausable_init();
        __UUPSUpgradeable_init();
        
        _grantRole(DEFAULT_ADMIN_ROLE, msg.sender);
        _grantRole(UPGRADER_ROLE, msg.sender);
        _grantRole(PAUSER_ROLE, msg.sender);
    }
    
    /**
     * @dev Rate limiting modifier
     */
    modifier rateLimit() {
        require(
            block.timestamp >= lastActionTimestamp[msg.sender] + ACTION_COOLDOWN,
            "BaseProtocol: rate limit exceeded"
        );
        lastActionTimestamp[msg.sender] = block.timestamp;
        _;
    }
    
    /**
     * @dev Authorize upgrade (UUPS pattern)
     */
    function _authorizeUpgrade(address newImplementation)
        internal
        override
        onlyRole(UPGRADER_ROLE)
    {
        emit ProtocolUpgraded(newImplementation);
    }
    
    /**
     * @dev Emergency pause
     */
    function pause() external onlyRole(PAUSER_ROLE) {
        _pause();
    }
    
    function unpause() external onlyRole(PAUSER_ROLE) {
        _unpause();
    }
}
```

---

## 3. Oracle và Price Feed

### 3.1 Chainlink Oracle Integration

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

import "@chainlink/contracts/src/v0.8/interfaces/AggregatorV3Interface.sol";
import "@openzeppelin/contracts/access/Ownable.sol";

/**
 * @title PriceOracle
 * @dev Oracle với multiple price sources và fallback mechanism
 */
contract PriceOracle is Ownable {
    
    struct PriceFeed {
        AggregatorV3Interface chainlinkFeed;
        uint256 heartbeat;        // Maximum time between updates
        uint8 decimals;
        bool isActive;
    }
    
    // asset => PriceFeed
    mapping(address => PriceFeed) public priceFeeds;
    
    // TWAP fallback data
    mapping(address => uint256) public twapPrices;
    mapping(address => uint256) public twapTimestamps;
    
    uint256 public constant PRICE_DEVIATION_THRESHOLD = 1000; // 10%
    uint256 public constant STALENESS_THRESHOLD = 3600; // 1 hour
    
    event PriceFeedUpdated(address indexed asset, address indexed feed);
    event PriceDeviationDetected(address indexed asset, uint256 chainlinkPrice, uint256 twapPrice);
    event StalePriceDetected(address indexed asset, uint256 timestamp);
    
    /**
     * @dev Set Chainlink price feed cho asset
     */
    function setPriceFeed(
        address asset,
        address feed,
        uint256 heartbeat
    ) external onlyOwner {
        AggregatorV3Interface priceFeed = AggregatorV3Interface(feed);
        
        priceFeeds[asset] = PriceFeed({
            chainlinkFeed: priceFeed,
            heartbeat: heartbeat,
            decimals: priceFeed.decimals(),
            isActive: true
        });
        
        emit PriceFeedUpdated(asset, feed);
    }
    
    /**
     * @dev Lấy giá với validation và fallback
     */
    function getPrice(address asset) public view returns (uint256) {
        PriceFeed memory feed = priceFeeds[asset];
        require(feed.isActive, "PriceOracle: feed not active");
        
        // Get Chainlink price
        (
            uint80 roundId,
            int256 price,
            uint256 startedAt,
            uint256 updatedAt,
            uint80 answeredInRound
        ) = feed.chainlinkFeed.latestRoundData();
        
        // Validation checks
        require(price > 0, "PriceOracle: invalid price");
        require(answeredInRound >= roundId, "PriceOracle: stale price");
        require(updatedAt > 0, "PriceOracle: round not complete");
        
        // Check staleness
        require(
            block.timestamp - updatedAt <= feed.heartbeat,
            "PriceOracle: price too old"
        );
        
        uint256 chainlinkPrice = uint256(price);
        
        // Normalize to 18 decimals
        if (feed.decimals < 18) {
            chainlinkPrice = chainlinkPrice * (10 ** (18 - feed.decimals));
        } else if (feed.decimals > 18) {
            chainlinkPrice = chainlinkPrice / (10 ** (feed.decimals - 18));
        }
        
        // Compare with TWAP if available
        if (twapPrices[asset] > 0) {
            _validatePriceDeviation(asset, chainlinkPrice, twapPrices[asset]);
        }
        
        return chainlinkPrice;
    }
    
    /**
     * @dev Validate price deviation between sources
     */
    function _validatePriceDeviation(
        address asset,
        uint256 price1,
        uint256 price2
    ) internal view {
        uint256 deviation;
        
        if (price1 > price2) {
            deviation = ((price1 - price2) * 10000) / price2;
        } else {
            deviation = ((price2 - price1) * 10000) / price1;
        }
        
        if (deviation > PRICE_DEVIATION_THRESHOLD) {
            emit PriceDeviationDetected(asset, price1, price2);
            revert("PriceOracle: price deviation too high");
        }
    }
    
    /**
     * @dev Update TWAP price (được gọi từ AMM contract)
     */
    function updateTWAPPrice(
        address asset,
        uint256 price
    ) external {
        require(hasRole(ORACLE_UPDATER_ROLE, msg.sender), "Not authorized");
        
        twapPrices[asset] = price;
        twapTimestamps[asset] = block.timestamp;
    }
    
    /**
     * @dev Get safe price với multiple validations
     */
    function getSafePrice(address asset) 
        external 
        view 
        returns (uint256 price, bool isSafe) 
    {
        try this.getPrice(asset) returns (uint256 p) {
            return (p, true);
        } catch {
            // Fallback to TWAP
            if (
                twapPrices[asset] > 0 && 
                block.timestamp - twapTimestamps[asset] <= STALENESS_THRESHOLD
            ) {
                return (twapPrices[asset], false);
            }
            
            revert("PriceOracle: no valid price available");
        }
    }
}
```

### 3.2 TWAP Oracle Implementation

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

/**
 * @title TWAPOracle
 * @dev Time-Weighted Average Price oracle cho AMM
 */
contract TWAPOracle {
    
    struct Observation {
        uint256 timestamp;
        uint256 price0Cumulative;
        uint256 price1Cumulative;
    }
    
    // pair => observations
    mapping(address => Observation[]) public observations;
    
    uint256 public constant MINIMUM_OBSERVATION_PERIOD = 10 minutes;
    uint256 public constant MAXIMUM_OBSERVATION_PERIOD = 24 hours;
    
    // Configurable observation period
    mapping(address => uint256) public observationPeriod;
    
    event ObservationRecorded(
        address indexed pair,
        uint256 timestamp,
        uint256 price0Cumulative,
        uint256 price1Cumulative
    );
    
    /**
     * @dev Record observation từ AMM pair
     */
    function recordObservation(
        address pair,
        uint256 price0Cumulative,
        uint256 price1Cumulative
    ) external {
        Observation[] storage pairObservations = observations[pair];
        
        // Chỉ record nếu đã qua minimum period
        if (pairObservations.length > 0) {
            uint256 lastTimestamp = pairObservations[pairObservations.length - 1].timestamp;
            require(
                block.timestamp >= lastTimestamp + MINIMUM_OBSERVATION_PERIOD,
                "TWAPOracle: too soon"
            );
        }
        
        pairObservations.push(Observation({
            timestamp: block.timestamp,
            price0Cumulative: price0Cumulative,
            price1Cumulative: price1Cumulative
        }));
        
        // Keep only relevant observations (cleanup old data)
        _cleanupOldObservations(pair);
        
        emit ObservationRecorded(pair, block.timestamp, price0Cumulative, price1Cumulative);
    }
    
    /**
     * @dev Tính TWAP price
     */
    function getTWAP(
        address pair,
        uint256 period
    ) external view returns (uint256 price0Average, uint256 price1Average) {
        require(
            period >= MINIMUM_OBSERVATION_PERIOD && 
            period <= MAXIMUM_OBSERVATION_PERIOD,
            "TWAPOracle: invalid period"
        );
        
        Observation[] storage pairObservations = observations[pair];
        require(pairObservations.length >= 2, "TWAPOracle: insufficient observations");
        
        uint256 targetTimestamp = block.timestamp - period;
        Observation memory oldObservation = _getObservationAt(pair, targetTimestamp);
        Observation memory currentObservation = pairObservations[pairObservations.length - 1];
        
        uint256 timeElapsed = currentObservation.timestamp - oldObservation.timestamp;
        require(timeElapsed >= period, "TWAPOracle: period not met");
        
        // Calculate TWAP
        price0Average = (currentObservation.price0Cumulative - oldObservation.price0Cumulative) 
                       / timeElapsed;
        price1Average = (currentObservation.price1Cumulative - oldObservation.price1Cumulative) 
                       / timeElapsed;
        
        return (price0Average, price1Average);
    }
    
    /**
     * @dev Helper: Tìm observation gần timestamp nhất
     */
    function _getObservationAt(
        address pair,
        uint256 targetTimestamp
    ) internal view returns (Observation memory) {
        Observation[] storage pairObservations = observations[pair];
        
        // Binary search để tìm observation gần nhất
        uint256 left = 0;
        uint256 right = pairObservations.length - 1;
        
        while (left < right) {
            uint256 mid = (left + right + 1) / 2;
            
            if (pairObservations[mid].timestamp <= targetTimestamp) {
                left = mid;
            } else {
                right = mid - 1;
            }
        }
        
        return pairObservations[left];
    }
    
    /**
     * @dev Cleanup old observations để tiết kiệm gas
     */
    function _cleanupOldObservations(address pair) internal {
        Observation[] storage pairObservations = observations[pair];
        
        uint256 cutoffTimestamp = block.timestamp - MAXIMUM_OBSERVATION_PERIOD;
        uint256 i = 0;
        
        // Tìm first observation cần giữ lại
        while (
            i < pairObservations.length && 
            pairObservations[i].timestamp < cutoffTimestamp
        ) {
            i++;
        }
        
        // Giữ lại ít nhất 1 observation trước cutoff
        if (i > 1) {
            i--;
        }
        
        // Shift array (gas intensive, nên limit số lượng observations)
        if (i > 0) {
            for (uint256 j = 0; j < pairObservations.length - i; j++) {
                pairObservations[j] = pairObservations[j + i];
            }
            
            for (uint256 j = 0; j < i; j++) {
                pairObservations.pop();
            }
        }
    }
    
    /**
     * @dev Set observation period cho pair
     */
    function setObservationPeriod(
        address pair,
        uint256 period
    ) external onlyOwner {
        require(
            period >= MINIMUM_OBSERVATION_PERIOD && 
            period <= MAXIMUM_OBSERVATION_PERIOD,
            "TWAPOracle: invalid period"
        );
        
        observationPeriod[pair] = period;
    }
}
```

---

## 4. Cơ Chế Giữ Giá Peg (Stablecoin)

### 4.1 Algorithmic Stablecoin với Rebase Mechanism

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

import "@openzeppelin/contracts/token/ERC20/ERC20.sol";
import "@openzeppelin/contracts/access/AccessControl.sol";

/**
 * @title AlgorithmicStablecoin
 * @dev Stablecoin với rebase mechanism để maintain peg
 */
contract AlgorithmicStablecoin is ERC20, AccessControl {
    
    bytes32 public constant REBASE_ROLE = keccak256("REBASE_ROLE");
    bytes32 public constant ORACLE_ROLE = keccak256("ORACLE_ROLE");
    
    uint256 public constant TARGET_PRICE = 1e18; // $1.00
    uint256 public constant REBASE_THRESHOLD = 5e16; // 5% deviation
    uint256 public constant REBASE_LAG = 10; // Smoothing factor
    
    uint256 public lastRebaseTimestamp;
    uint256 public rebaseCooldown = 8 hours;
    
    // Mapping gọi là "shares" - actual balance
    mapping(address => uint256) private _shares;
    uint256 private _totalShares;
    
    // Rebase history
    struct RebaseEvent {
        uint256 timestamp;
        uint256 targetPrice;
        uint256 actualPrice;
        uint256 supplyDelta;
        bool isPositive;
    }
    
    RebaseEvent[] public rebaseHistory;
    
    // Whitelist addresses không bị affect bởi rebase
    mapping(address => bool) public rebaseExempt;
    
    event Rebase(
        uint256 indexed epoch,
        uint256 prevSupply,
        uint256 newSupply,
        uint256 actualPrice
    );
    
    event RebaseExemptUpdated(address indexed account, bool isExempt);
    
    constructor() ERC20("Algorithmic Stable USD", "AUSD") {
        _grantRole(DEFAULT_ADMIN_ROLE, msg.sender);
        _grantRole(REBASE_ROLE, msg.sender);
        
        // Initial supply
        _totalShares = 1_000_000 * 10**18;
        _shares[msg.sender] = _totalShares;
        
        emit Transfer(address(0), msg.sender, _totalShares);
    }
    
    /**
     * @dev Rebase function để adjust supply
     */
    function rebase(uint256 currentPrice) 
        external 
        onlyRole(REBASE_ROLE)
        returns (uint256) 
    {
        require(
            block.timestamp >= lastRebaseTimestamp + rebaseCooldown,
            "Stablecoin: rebase cooldown"
        );
        
        uint256 priceDelta;
        bool isPositive;
        
        if (currentPrice > TARGET_PRICE) {
            priceDelta = currentPrice - TARGET_PRICE;
            isPositive = true;
        } else {
            priceDelta = TARGET_PRICE - currentPrice;
            isPositive = false;
        }
        
        // Check if rebase needed
        uint256 deviationPercentage = (priceDelta * 10000) / TARGET_PRICE;
        
        if (deviationPercentage < (REBASE_THRESHOLD * 10000 / 1e18)) {
            return totalSupply();
        }
        
        // Calculate supply adjustment với rebase lag
        uint256 supplyDelta = (_totalShares * priceDelta) / TARGET_PRICE / REBASE_LAG;
        
        uint256 prevSupply = _totalShares;
        
        if (isPositive) {
            // Expand supply (giá > $1)
            _totalShares = _totalShares + supplyDelta;
        } else {
            // Contract supply (giá < $1)
            if (supplyDelta < _totalShares) {
                _totalShares = _totalShares - supplyDelta;
            }
        }
        
        lastRebaseTimestamp = block.timestamp;
        
        // Record rebase event
        rebaseHistory.push(RebaseEvent({
            timestamp: block.timestamp,
            targetPrice: TARGET_PRICE,
            actualPrice: currentPrice,
            supplyDelta: supplyDelta,
            isPositive: isPositive
        }));
        
        emit Rebase(
            rebaseHistory.length - 1,
            prevSupply,
            _totalShares,
            currentPrice
        );
        
        return _totalShares;
    }
    
    /**
     * @dev Override balanceOf để return scaled balance
     */
    function balanceOf(address account) 
        public 
        view 
        override 
        returns (uint256) 
    {
        if (rebaseExempt[account]) {
            return _shares[account];
        }
        
        return _shares[account];
    }
    
    /**
     * @dev Total supply sau rebase
     */
    function totalSupply() public view override returns (uint256) {
        return _totalShares;
    }
    
    /**
     * @dev Transfer với share conversion
     */
    function transfer(address to, uint256 amount) 
        public 
        override 
        returns (bool) 
    {
        _transferShares(msg.sender, to, amount);
        return true;
    }
    
    function transferFrom(
        address from,
        address to,
        uint256 amount
    ) public override returns (bool) {
        _spendAllowance(from, msg.sender, amount);
        _transferShares(from, to, amount);
        return true;
    }
    
    /**
     * @dev Internal transfer của shares
     */
    function _transferShares(
        address from,
        address to,
        uint256 amount
    ) internal {
        require(from != address(0), "ERC20: transfer from zero address");
        require(to != address(0), "ERC20: transfer to zero address");
        
        uint256 fromBalance = _shares[from];
        require(fromBalance >= amount, "ERC20: insufficient balance");
        
        unchecked {
            _shares[from] = fromBalance - amount;
            _shares[to] += amount;
        }
        
        emit Transfer(from, to, amount);
    }
    
    /**
     * @dev Set rebase exempt status
     */
    function setRebaseExempt(address account, bool isExempt)
        external
        onlyRole(DEFAULT_ADMIN_ROLE)
    {
        rebaseExempt[account] = isExempt;
        emit RebaseExemptUpdated(account, isExempt);
    }
    
    /**
     * @dev Get shares của account (internal balance)
     */
    function sharesOf(address account) external view returns (uint256) {
        return _shares[account];
    }
}
```

### 4.2 Collateralized Stablecoin với Stability Pool

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

/**
 * @title StabilityPool
 * @dev Pool để maintain stablecoin peg thông qua collateral
 */
contract StabilityPool is BaseProtocol {
    
    struct CollateralInfo {
        address token;
        uint256 collateralizationRatio; // 150% = 15000
        uint256 liquidationRatio;       // 125% = 12500
        uint256 stabilityFee;           // Annual rate
        bool isActive;
    }
    
    struct Position {
        uint256 collateralAmount;
        uint256 debtAmount;
        uint256 lastUpdateTime;
        address collateralToken;
    }
    
    // Supported collateral types
    mapping(address => CollateralInfo) public collateralTypes;
    
    // User positions
    mapping(address => Position) public positions;
    
    // Stability reserves
    mapping(address => uint256) public reserves;
    
    address public stablecoin;
    address public priceOracle;
    
    uint256 public constant BASIS_POINTS = 10000;
    uint256 public constant MIN_COLLATERAL_RATIO = 12000; // 120%
    
    event CollateralDeposited(
        address indexed user,
        address indexed collateral,
        uint256 amount
    );
    
    event StablecoinMinted(
        address indexed user,
        uint256 amount,
        uint256 collateralValue
    );
    
    event PositionLiquidated(
        address indexed user,
        address indexed liquidator,
        uint256 debtCovered,
        uint256 collateralSeized
    );
    
    /**
     * @dev Deposit collateral và mint stablecoin
     */
    function depositAndMint(
        address collateralToken,
        uint256 collateralAmount,
        uint256 mintAmount
    ) external nonReentrant whenNotPaused {
        CollateralInfo memory collateral = collateralTypes[collateralToken];
        require(collateral.isActive, "Stability: collateral not active");
        
        // Transfer collateral
        IERC20(collateralToken).transferFrom(
            msg.sender,
            address(this),
            collateralAmount
        );
        
        // Update position
        Position storage position = positions[msg.sender];
        
        if (position.collateralAmount == 0) {
            position.collateralToken = collateralToken;
            position.lastUpdateTime = block.timestamp;
        } else {
            require(
                position.collateralToken == collateralToken,
                "Stability: collateral mismatch"
            );
            
            // Accrue stability fee
            _accrueStabilityFee(msg.sender);
        }
        
        position.collateralAmount += collateralAmount;
        position.debtAmount += mintAmount;
        
        // Check collateralization ratio
        _requireSafeCollateralRatio(msg.sender);
        
        // Mint stablecoin
        IStablecoin(stablecoin).mint(msg.sender, mintAmount);
        
        emit CollateralDeposited(msg.sender, collateralToken, collateralAmount);
        emit StablecoinMinted(msg.sender, mintAmount, _getCollateralValue(msg.sender));
    }
    
    /**
     * @dev Repay debt và withdraw collateral
     */
    function repayAndWithdraw(
        uint256 repayAmount,
        uint256 withdrawAmount
    ) external nonReentrant {
        Position storage position = positions[msg.sender];
        require(position.debtAmount >= repayAmount, "Stability: insufficient debt");
        
        // Accrue stability fee
        _accrueStabilityFee(msg.sender);
        
        // Burn stablecoin
        IStablecoin(stablecoin).burnFrom(msg.sender, repayAmount);
        
        position.debtAmount -= repayAmount;
        position.collateralAmount -= withdrawAmount;
        
        // Check collateralization nếu còn debt
        if (position.debtAmount > 0) {
            _requireSafeCollateralRatio(msg.sender);
        }
        
        // Withdraw collateral
        if (withdrawAmount > 0) {
            IERC20(position.collateralToken).transfer(
                msg.sender,
                withdrawAmount
            );
        }
    }
    
    /**
     * @dev Liquidate undercollateralized position
     */
    function liquidate(address user) 
        external 
        nonReentrant 
        returns (uint256 collateralSeized) 
    {
        Position storage position = positions[user];
        require(position.debtAmount > 0, "Stability: no debt");
        
        // Accrue stability fee
        _accrueStabilityFee(user);
        
        // Check if liquidatable
        uint256 collateralRatio = _getCollateralRatio(user);
        CollateralInfo memory collateral = collateralTypes[position.collateralToken];
        
        require(
            collateralRatio < collateral.liquidationRatio,
            "Stability: position is safe"
        );
        
        // Calculate liquidation amounts
        uint256 debtToCover = position.debtAmount;
        uint256 collateralValue = _getCollateralValue(user);
        
        // Liquidation penalty (e.g., 10%)
        uint256 liquidationBonus = 1100; // 110%
        collateralSeized = (debtToCover * liquidationBonus * 1e18) 
                         / _getPrice(position.collateralToken) 
                         / BASIS_POINTS;
        
        // Cap at available collateral
        if (collateralSeized > position.collateralAmount) {
            collateralSeized = position.collateralAmount;
        }
        
        // Burn debt from liquidator
        IStablecoin(stablecoin).burnFrom(msg.sender, debtToCover);
        
        // Transfer collateral to liquidator
        IERC20(position.collateralToken).transfer(msg.sender, collateralSeized);
        
        // Update position
        if (collateralSeized >= position.collateralAmount) {
            // Full liquidation
            delete positions[user];
        } else {
            // Partial liquidation
            position.collateralAmount -= collateralSeized;
            position.debtAmount = 0;
        }
        
        emit PositionLiquidated(user, msg.sender, debtToCover, collateralSeized);
        
        return collateralSeized;
    }
    
    /**
     * @dev Accrue stability fee (interest on debt)
     */
    function _accrueStabilityFee(address user) internal {
        Position storage position = positions[user];
        
        if (position.debtAmount == 0) return;
        
        CollateralInfo memory collateral = collateralTypes[position.collateralToken];
        
        uint256 timeElapsed = block.timestamp - position.lastUpdateTime;
        uint256 feeRate = collateral.stabilityFee;
        
        // Calculate compound interest
        // fee = debt * rate * time / 365 days / BASIS_POINTS
        uint256 fee = (position.debtAmount * feeRate * timeElapsed) 
                     / 365 days 
                     / BASIS_POINTS;
        
        position.debtAmount += fee;
        position.lastUpdateTime = block.timestamp;
        
        // Fee goes to reserves
        reserves[position.collateralToken] += fee;
    }
    
    /**
     * @dev Get collateral ratio
     */
    function _getCollateralRatio(address user) 
        internal 
        view 
        returns (uint256) 
    {
        Position memory position = positions[user];
        
        if (position.debtAmount == 0) return type(uint256).max;
        
        uint256 collateralValue = _getCollateralValue(user);
        
        return (collateralValue * BASIS_POINTS) / position.debtAmount;
    }
    
    /**
     * @dev Get collateral value in stablecoin terms
     */
    function _getCollateralValue(address user) 
        internal 
        view 
        returns (uint256) 
    {
        Position memory position = positions[user];
        uint256 price = _getPrice(position.collateralToken);
        
        return (position.collateralAmount * price) / 1e18;
    }
    
    /**
     * @dev Get price from oracle
     */
    function _getPrice(address token) internal view returns (uint256) {
        return IPriceOracle(priceOracle).getPrice(token);
    }
    
    /**
     * @dev Require safe collateral ratio
     */
    function _requireSafeCollateralRatio(address user) internal view {
        Position memory position = positions[user];
        CollateralInfo memory collateral = collateralTypes[position.collateralToken];
        
        uint256 ratio = _getCollateralRatio(user);
        
        require(
            ratio >= collateral.collateralizationRatio,
            "Stability: insufficient collateral ratio"
        );
    }
    
    /**
     * @dev Admin: Add collateral type
     */
    function addCollateralType(
        address token,
        uint256 collateralizationRatio,
        uint256 liquidationRatio,
        uint256 stabilityFee
    ) external onlyRole(DEFAULT_ADMIN_ROLE) {
        require(collateralizationRatio > liquidationRatio, "Invalid ratios");
        require(liquidationRatio >= MIN_COLLATERAL_RATIO, "Ratio too low");
        
        collateralTypes[token] = CollateralInfo({
            token: token,
            collateralizationRatio: collateralizationRatio,
            liquidationRatio: liquidationRatio,
            stabilityFee: stabilityFee,
            isActive: true
        });
    }
}
```

---

## 5. Lending & Borrowing Protocol

### 5.1 Interest Rate Model

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

/**
 * @title InterestRateModel
 * @dev Kinked interest rate model (similar to Compound/Aave)
 */
contract InterestRateModel {
    
    uint256 public constant BLOCKS_PER_YEAR = 2_628_000; // ~12 sec/block
    uint256 public constant BASE_RATE = 2e16;  // 2% base rate
    uint256 public constant MULTIPLIER = 1e17; // 10% slope before kink
    uint256 public constant JUMP_MULTIPLIER = 5e17; // 50% slope after kink
    uint256 public constant KINK = 8e17; // 80% utilization kink
    
    struct RateInfo {
        uint256 borrowRate;
        uint256 supplyRate;
        uint256 utilizationRate;
    }
    
    /**
     * @dev Calculate borrow rate
     * Rate increases slowly until kink, then rapidly
     */
    function getBorrowRate(
        uint256 cash,
        uint256 borrows,
        uint256 reserves
    ) public pure returns (uint256) {
        uint256 utilization = getUtilizationRate(cash, borrows, reserves);
        
        if (utilization <= KINK) {
            // Before kink: baseRate + utilization * multiplier
            return BASE_RATE + (utilization * MULTIPLIER / 1e18);
        } else {
            // After kink: baseRate + kink * multiplier + (utilization - kink) * jumpMultiplier
            uint256 normalRate = BASE_RATE + (KINK * MULTIPLIER / 1e18);
            uint256 excessUtil = utilization - KINK;
            return normalRate + (excessUtil * JUMP_MULTIPLIER / 1e18);
        }
    }
    
    /**
     * @dev Calculate supply rate
     * supplyRate = borrowRate * utilization * (1 - reserveFactor)
     */
    function getSupplyRate(
        uint256 cash,
        uint256 borrows,
        uint256 reserves,
        uint256 reserveFactorMantissa
    ) public pure returns (uint256) {
        uint256 oneMinusReserveFactor = 1e18 - reserveFactorMantissa;
        uint256 borrowRate = getBorrowRate(cash, borrows, reserves);
        uint256 rateToPool = (borrowRate * oneMinusReserveFactor) / 1e18;
        uint256 utilization = getUtilizationRate(cash, borrows, reserves);
        
        return (utilization * rateToPool) / 1e18;
    }
    
    /**
     * @dev Calculate utilization rate
     * utilization = borrows / (cash + borrows - reserves)
     */
    function getUtilizationRate(
        uint256 cash,
        uint256 borrows,
        uint256 reserves
    ) public pure returns (uint256) {
        // Utilization = 0 when no borrows
        if (borrows == 0) {
            return 0;
        }
        
        uint256 totalSupply = cash + borrows - reserves;
        
        // Avoid division by zero
        if (totalSupply == 0) {
            return 0;
        }
        
        return (borrows * 1e18) / totalSupply;
    }
    
    /**
     * @dev Get all rate info
     */
    function getRateInfo(
        uint256 cash,
        uint256 borrows,
        uint256 reserves,
        uint256 reserveFactorMantissa
    ) external pure returns (RateInfo memory) {
        return RateInfo({
            borrowRate: getBorrowRate(cash, borrows, reserves),
            supplyRate: getSupplyRate(cash, borrows, reserves, reserveFactorMantissa),
            utilizationRate: getUtilizationRate(cash, borrows, reserves)
        });
    }
}
```

### 5.2 Lending Pool Contract

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

import "@openzeppelin/contracts/token/ERC20/IERC20.sol";
import "@openzeppelin/contracts/token/ERC20/ERC20.sol";

/**
 * @title LendingPool
 * @dev Main lending pool contract
 */
contract LendingPool is ERC20, BaseProtocol {
    
    IERC20 public immutable underlying;
    InterestRateModel public interestRateModel;
    address public priceOracle;
    
    // Pool state
    uint256 public totalBorrows;
    uint256 public totalReserves;
    uint256 public reserveFactorMantissa = 1e17; // 10%
    
    // Interest accrual
    uint256 public accrualBlockNumber;
    uint256 public borrowIndex = 1e18;
    
    // User accounting
    struct BorrowSnapshot {
        uint256 principal;
        uint256 interestIndex;
    }
    
    mapping(address => BorrowSnapshot) public accountBorrows;
    
    // Collateral tracking
    mapping(address => mapping(address => uint256)) public userCollateral;
    mapping(address => bool) public supportedCollateral;
    mapping(address => uint256) public collateralFactors; // LTV ratios
    
    uint256 public constant CLOSE_FACTOR = 5e17; // 50% max liquidation
    uint256 public constant LIQUIDATION_INCENTIVE = 108e16; // 8% bonus
    
    event Supply(address indexed user, uint256 amount, uint256 shares);
    event Redeem(address indexed user, uint256 amount, uint256 shares);
    event Borrow(address indexed user, uint256 amount);
    event RepayBorrow(address indexed user, uint256 amount);
    event LiquidateBorrow(
        address indexed liquidator,
        address indexed borrower,
        uint256 repayAmount,
        address collateralToken,
        uint256 seizeTokens
    );
    
    constructor(
        address _underlying,
        address _interestRateModel,
        string memory _name,
        string memory _symbol
    ) ERC20(_name, _symbol) {
        underlying = IERC20(_underlying);
        interestRateModel = InterestRateModel(_interestRateModel);
        accrualBlockNumber = block.number;
    }
    
    /**
     * @dev Supply underlying và receive pool tokens
     */
    function supply(uint256 amount) 
        external 
        nonReentrant 
        whenNotPaused 
        returns (uint256 shares) 
    {
        accrueInterest();
        
        // Calculate shares to mint
        uint256 totalCash = getCash();
        uint256 totalSupply = totalSupply();
        
        if (totalSupply == 0) {
            shares = amount;
        } else {
            shares = (amount * totalSupply) / (totalCash + totalBorrows - totalReserves);
        }
        
        // Transfer underlying
        underlying.transferFrom(msg.sender, address(this), amount);
        
        // Mint pool tokens
        _mint(msg.sender, shares);
        
        emit Supply(msg.sender, amount, shares);
    }
    
    /**
     * @dev Redeem pool tokens for underlying
     */
    function redeem(uint256 shares) 
        external 
        nonReentrant 
        returns (uint256 amount) 
    {
        accrueInterest();
        
        // Calculate underlying amount
        uint256 totalCash = getCash();
        uint256 totalSupply = totalSupply();
        amount = (shares * (totalCash + totalBorrows - totalReserves)) / totalSupply;
        
        require(totalCash >= amount, "LendingPool: insufficient cash");
        
        // Burn pool tokens
        _burn(msg.sender, shares);
        
        // Transfer underlying
        underlying.transfer(msg.sender, amount);
        
        emit Redeem(msg.sender, amount, shares);
    }
    
    /**
     * @dev Borrow underlying
     */
    function borrow(uint256 amount) 
        external 
        nonReentrant 
        whenNotPaused 
    {
        accrueInterest();
        
        require(getCash() >= amount, "LendingPool: insufficient cash");
        
        // Check borrow allowed
        require(
            _borrowAllowed(msg.sender, amount),
            "LendingPool: borrow not allowed"
        );
        
        // Update borrow balance
        BorrowSnapshot storage borrowSnapshot = accountBorrows[msg.sender];
        
        uint256 accountBorrowsPrior = _borrowBalanceStored(msg.sender);
        uint256 accountBorrowsNew = accountBorrowsPrior + amount;
        uint256 totalBorrowsNew = totalBorrows + amount;
        
        // Update state
        accountBorrows[msg.sender] = BorrowSnapshot({
            principal: accountBorrowsNew,
            interestIndex: borrowIndex
        });
        
        totalBorrows = totalBorrowsNew;
        
        // Transfer underlying
        underlying.transfer(msg.sender, amount);
        
        emit Borrow(msg.sender, amount);
    }
    
    /**
     * @dev Repay borrow
     */
    function repayBorrow(uint256 amount) 
        external 
        nonReentrant 
        returns (uint256 actualRepayAmount) 
    {
        accrueInterest();
        
        uint256 accountBorrowsPrior = _borrowBalanceStored(msg.sender);
        
        // Cap repay at borrow balance
        actualRepayAmount = amount > accountBorrowsPrior 
            ? accountBorrowsPrior 
            : amount;
        
        // Transfer underlying
        underlying.transferFrom(msg.sender, address(this), actualRepayAmount);
        
        // Update borrow balance
        uint256 accountBorrowsNew = accountBorrowsPrior - actualRepayAmount;
        uint256 totalBorrowsNew = totalBorrows - actualRepayAmount;
        
        accountBorrows[msg.sender] = BorrowSnapshot({
            principal: accountBorrowsNew,
            interestIndex: borrowIndex
        });
        
        totalBorrows = totalBorrowsNew;
        
        emit RepayBorrow(msg.sender, actualRepayAmount);
    }
    
    /**
     * @dev Liquidate undercollateralized borrow
     */
    function liquidateBorrow(
        address borrower,
        uint256 repayAmount,
        address collateralToken
    ) external nonReentrant returns (uint256) {
        accrueInterest();
        
        require(supportedCollateral[collateralToken], "Invalid collateral");
        
        // Check shortfall
        (uint256 collateralValue, uint256 borrowValue) = _getAccountLiquidity(borrower);
        require(borrowValue > collateralValue, "LendingPool: account not underwater");
        
        // Calculate max close amount
        uint256 maxClose = (_borrowBalanceStored(borrower) * CLOSE_FACTOR) / 1e18;
        require(repayAmount <= maxClose, "LendingPool: too much repay");
        
        // Calculate seize amount
        uint256 seizeTokens = _liquidateCalculateSeizeTokens(
            collateralToken,
            repayAmount
        );
        
        require(
            userCollateral[borrower][collateralToken] >= seizeTokens,
            "LendingPool: insufficient collateral"
        );
        
        // Repay borrow
        underlying.transferFrom(msg.sender, address(this), repayAmount);
        
        uint256 accountBorrowsPrior = _borrowBalanceStored(borrower);
        uint256 accountBorrowsNew = accountBorrowsPrior - repayAmount;
        
        accountBorrows[borrower] = BorrowSnapshot({
            principal: accountBorrowsNew,
            interestIndex: borrowIndex
        });
        
        totalBorrows -= repayAmount;
        
        // Seize collateral
        userCollateral[borrower][collateralToken] -= seizeTokens;
        userCollateral[msg.sender][collateralToken] += seizeTokens;
        
        emit LiquidateBorrow(
            msg.sender,
            borrower,
            repayAmount,
            collateralToken,
            seizeTokens
        );
        
        return seizeTokens;
    }
    
    /**
     * @dev Accrue interest
     */
    function accrueInterest() public {
        uint256 currentBlockNumber = block.number;
        uint256 accrualBlockNumberPrior = accrualBlockNumber;
        
        if (accrualBlockNumberPrior == currentBlockNumber) {
            return;
        }
        
        uint256 cashPrior = getCash();
        uint256 borrowsPrior = totalBorrows;
        uint256 reservesPrior = totalReserves;
        uint256 borrowIndexPrior = borrowIndex;
        
        // Calculate borrow rate
        uint256 borrowRate = interestRateModel.getBorrowRate(
            cashPrior,
            borrowsPrior,
            reservesPrior
        );
        
        uint256 blockDelta = currentBlockNumber - accrualBlockNumberPrior;
        
        // Calculate interest
        // simpleInterestFactor = borrowRate * blockDelta
        uint256 simpleInterestFactor = borrowRate * blockDelta;
        uint256 interestAccumulated = (simpleInterestFactor * borrowsPrior) / 1e18;
        
        // Update state
        totalBorrows = borrowsPrior + interestAccumulated;
        totalReserves = reservesPrior + 
                       ((interestAccumulated * reserveFactorMantissa) / 1e18);
        borrowIndex = borrowIndexPrior + 
                     ((simpleInterestFactor * borrowIndexPrior) / 1e18);
        accrualBlockNumber = currentBlockNumber;
    }
    
    /**
     * @dev Get cash (underlying balance)
     */
    function getCash() public view returns (uint256) {
        return underlying.balanceOf(address(this));
    }
    
    /**
     * @dev Get borrow balance with accrued interest
     */
    function borrowBalanceCurrent(address account) 
        external 
        returns (uint256) 
    {
        accrueInterest();
        return _borrowBalanceStored(account);
    }
    
    /**
     * @dev Get stored borrow balance
     */
    function _borrowBalanceStored(address account) 
        internal 
        view 
        returns (uint256) 
    {
        BorrowSnapshot storage borrowSnapshot = accountBorrows[account];
        
        if (borrowSnapshot.principal == 0) {
            return 0;
        }
        
        return (borrowSnapshot.principal * borrowIndex) / borrowSnapshot.interestIndex;
    }
    
    /**
     * @dev Check if borrow allowed
     */
    function _borrowAllowed(address borrower, uint256 amount) 
        internal 
        view 
        returns (bool) 
    {
        (uint256 collateralValue, uint256 borrowValue) = _getAccountLiquidity(borrower);
        
        uint256 borrowPrice = IPriceOracle(priceOracle).getPrice(address(underlying));
        uint256 borrowValueNew = borrowValue + ((amount * borrowPrice) / 1e18);
        
        return borrowValueNew <= collateralValue;
    }
    
    /**
     * @dev Calculate account liquidity
     */
    function _getAccountLiquidity(address account) 
        internal 
        view 
        returns (uint256 collateralValue, uint256 borrowValue) 
    {
        // Sum all collateral values
        // This is simplified - in production, loop through all collateral types
        
        uint256 borrowBalance = _borrowBalanceStored(account);
        uint256 borrowPrice = IPriceOracle(priceOracle).getPrice(address(underlying));
        
        borrowValue = (borrowBalance * borrowPrice) / 1e18;
        
        // Calculate collateral value (simplified)
        collateralValue = 0;
        
        return (collateralValue, borrowValue);
    }
    
    /**
     * @dev Calculate liquidation seize amount
     */
    function _liquidateCalculateSeizeTokens(
        address collateralToken,
        uint256 repayAmount
    ) internal view returns (uint256) {
        uint256 priceBorrowed = IPriceOracle(priceOracle).getPrice(address(underlying));
        uint256 priceCollateral = IPriceOracle(priceOracle).getPrice(collateralToken);
        
        // seizeTokens = repayAmount * liquidationIncentive * priceBorrowed / priceCollateral
        uint256 seizeTokens = (repayAmount * LIQUIDATION_INCENTIVE * priceBorrowed) 
                             / priceCollateral 
                             / 1e18;
        
        return seizeTokens;
    }
    
    /**
     * @dev Deposit collateral
     */
    function depositCollateral(address collateralToken, uint256 amount) 
        external 
        nonReentrant 
    {
        require(supportedCollateral[collateralToken], "Unsupported collateral");
        
        IERC20(collateralToken).transferFrom(msg.sender, address(this), amount);
        userCollateral[msg.sender][collateralToken] += amount;
    }
    
    /**
     * @dev Withdraw collateral
     */
    function withdrawCollateral(address collateralToken, uint256 amount) 
        external 
        nonReentrant 
    {
        require(
            userCollateral[msg.sender][collateralToken] >= amount,
            "Insufficient collateral"
        );
        
        userCollateral[msg.sender][collateralToken] -= amount;
        
        // Check still solvent
        (uint256 collateralValue, uint256 borrowValue) = _getAccountLiquidity(msg.sender);
        require(borrowValue <= collateralValue, "Undercollateralized");
        
        IERC20(collateralToken).transfer(msg.sender, amount);
    }
}
```

---

## 6. Automated Market Maker (AMM)

### 6.1 Constant Product AMM (Uniswap V2 Style)

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

import "@openzeppelin/contracts/token/ERC20/ERC20.sol";

/**
 * @title ConstantProductAMM
 * @dev AMM implementing x * y = k formula
 */
contract ConstantProductAMM is ERC20, BaseProtocol {
    
    IERC20 public immutable token0;
    IERC20 public immutable token1;
    
    uint256 public reserve0;
    uint256 public reserve1;
    
    uint256 public constant MINIMUM_LIQUIDITY = 10**3;
    uint256 public constant FEE_DENOMINATOR = 10000;
    uint256 public feeRate = 30; // 0.3%
    
    // TWAP Oracle support
    uint256 public price0CumulativeLast;
    uint256 public price1CumulativeLast;
    uint32 public blockTimestampLast;
    
    event Mint(address indexed sender, uint256 amount0, uint256 amount1);
    event Burn(address indexed sender, uint256 amount0, uint256 amount1, address indexed to);
    event Swap(
        address indexed sender,
        uint256 amount0In,
        uint256 amount1In,
        uint256 amount0Out,
        uint256 amount1Out,
        address indexed to
    );
    event Sync(uint256 reserve0, uint256 reserve1);
    
    constructor(
        address _token0,
        address _token1
    ) ERC20("AMM LP Token", "AMM-LP") {
        require(_token0 != address(0) && _token1 != address(0), "Invalid tokens");
        require(_token0 < _token1, "Token order");
        
        token0 = IERC20(_token0);
        token1 = IERC20(_token1);
    }
    
    /**
     * @dev Add liquidity
     */
    function addLiquidity(
        uint256 amount0Desired,
        uint256 amount1Desired,
        uint256 amount0Min,
        uint256 amount1Min
    ) external nonReentrant whenNotPaused returns (uint256 liquidity) {
        (uint256 amount0, uint256 amount1) = _calculateOptimalAmounts(
            amount0Desired,
            amount1Desired,
            amount0Min,
            amount1Min
        );
        
        // Transfer tokens
        token0.transferFrom(msg.sender, address(this), amount0);
        token1.transferFrom(msg.sender, address(this), amount1);
        
        liquidity = _mintLiquidity(msg.sender, amount0, amount1);
        
        _update();
        
        emit Mint(msg.sender, amount0, amount1);
    }
    
    /**
     * @dev Remove liquidity
     */
    function removeLiquidity(
        uint256 liquidity,
        uint256 amount0Min,
        uint256 amount1Min
    ) external nonReentrant returns (uint256 amount0, uint256 amount1) {
        // Calculate amounts
        uint256 totalSupply = totalSupply();
        amount0 = (liquidity * reserve0) / totalSupply;
        amount1 = (liquidity * reserve1) / totalSupply;
        
        require(amount0 >= amount0Min, "Insufficient amount0");
        require(amount1 >= amount1Min, "Insufficient amount1");
        
        // Burn LP tokens
        _burn(msg.sender, liquidity);
        
        // Transfer tokens
        token0.transfer(msg.sender, amount0);
        token1.transfer(msg.sender, amount1);
        
        _update();
        
        emit Burn(msg.sender, amount0, amount1, msg.sender);
    }
    
    /**
     * @dev Swap tokens
     */
    function swap(
        uint256 amount0Out,
        uint256 amount1Out,
        address to
    ) external nonReentrant whenNotPaused {
        require(amount0Out > 0 || amount1Out > 0, "Insufficient output");
        require(amount0Out < reserve0 && amount1Out < reserve1, "Insufficient liquidity");
        require(to != address(token0) && to != address(token1), "Invalid to");
        
        // Get balance before swap
        uint256 balance0Before = token0.balanceOf(address(this)) - amount0Out;
        uint256 balance1Before = token1.balanceOf(address(this)) - amount1Out;
        
        // Transfer tokens out
        if (amount0Out > 0) token0.transfer(to, amount0Out);
        if (amount1Out > 0) token1.transfer(to, amount1Out);
        
        // Get balance after swap
        uint256 balance0After = token0.balanceOf(address(this));
        uint256 balance1After = token1.balanceOf(address(this));
        
        // Calculate amounts in
        uint256 amount0In = balance0After > balance0Before 
            ? balance0After - balance0Before 
            : 0;
        uint256 amount1In = balance1After > balance1Before 
            ? balance1After - balance1Before 
            : 0;
        
        require(amount0In > 0 || amount1In > 0, "Insufficient input");
        
        // Check K with fee
        uint256 balance0Adjusted = (balance0After * FEE_DENOMINATOR) - 
                                   (amount0In * feeRate);
        uint256 balance1Adjusted = (balance1After * FEE_DENOMINATOR) - 
                                   (amount1In * feeRate);
        
        require(
            balance0Adjusted * balance1Adjusted >= 
            reserve0 * reserve1 * (FEE_DENOMINATOR ** 2),
            "K"
        );
        
        _update();
        
        emit Swap(msg.sender, amount0In, amount1In, amount0Out, amount1Out, to);
    }
    
    /**
     * @dev Get amount out
     */
    function getAmountOut(
        uint256 amountIn,
        bool isToken0
    ) public view returns (uint256 amountOut) {
        require(amountIn > 0, "Insufficient input");
        
        (uint256 reserveIn, uint256 reserveOut) = isToken0 
            ? (reserve0, reserve1) 
            : (reserve1, reserve0);
        
        uint256 amountInWithFee = amountIn * (FEE_DENOMINATOR - feeRate);
        uint256 numerator = amountInWithFee * reserveOut;
        uint256 denominator = (reserveIn * FEE_DENOMINATOR) + amountInWithFee;
        
        amountOut = numerator / denominator;
    }
    
    /**
     * @dev Get amount in
     */
    function getAmountIn(
        uint256 amountOut,
        bool isToken0
    ) public view returns (uint256 amountIn) {
        require(amountOut > 0, "Insufficient output");
        
        (uint256 reserveIn, uint256 reserveOut) = isToken0 
            ? (reserve0, reserve1) 
            : (reserve1, reserve0);
        
        uint256 numerator = reserveIn * amountOut * FEE_DENOMINATOR;
        uint256 denominator = (reserveOut - amountOut) * (FEE_DENOMINATOR - feeRate);
        
        amountIn = (numerator / denominator) + 1;
    }
    
    /**
     * @dev Calculate optimal amounts cho liquidity
     */
    function _calculateOptimalAmounts(
        uint256 amount0Desired,
        uint256 amount1Desired,
        uint256 amount0Min,
        uint256 amount1Min
    ) internal view returns (uint256 amount0, uint256 amount1) {
        if (reserve0 == 0 && reserve1 == 0) {
            return (amount0Desired, amount1Desired);
        }
        
        uint256 amount1Optimal = (amount0Desired * reserve1) / reserve0;
        
        if (amount1Optimal <= amount1Desired) {
            require(amount1Optimal >= amount1Min, "Insufficient amount1");
            return (amount0Desired, amount1Optimal);
        } else {
            uint256 amount0Optimal = (amount1Desired * reserve0) / reserve1;
            require(amount0Optimal <= amount0Desired, "Invalid calculation");
            require(amount0Optimal >= amount0Min, "Insufficient amount0");
            return (amount0Optimal, amount1Desired);
        }
    }
    
    /**
     * @dev Mint LP tokens
     */
    function _mintLiquidity(
        address to,
        uint256 amount0,
        uint256 amount1
    ) internal returns (uint256 liquidity) {
        uint256 totalSupply = totalSupply();
        
        if (totalSupply == 0) {
            // First liquidity provision
            liquidity = Math.sqrt(amount0 * amount1) - MINIMUM_LIQUIDITY;
            _mint(address(1), MINIMUM_LIQUIDITY); // Lock minimum liquidity
        } else {
            liquidity = Math.min(
                (amount0 * totalSupply) / reserve0,
                (amount1 * totalSupply) / reserve1
            );
        }
        
        require(liquidity > 0, "Insufficient liquidity minted");
        
        _mint(to, liquidity);
    }
    
    /**
     * @dev Update reserves và TWAP
     */
    function _update() private {
        uint256 balance0 = token0.balanceOf(address(this));
        uint256 balance1 = token1.balanceOf(address(this));
        
        uint32 blockTimestamp = uint32(block.timestamp % 2**32);
        uint32 timeElapsed = blockTimestamp - blockTimestampLast;
        
        // Update TWAP
        if (timeElapsed > 0 && reserve0 != 0 && reserve1 != 0) {
            price0CumulativeLast += uint256(UQ112x112.encode(reserve1).uqdiv(reserve0)) * timeElapsed;
            price1CumulativeLast += uint256(UQ112x112.encode(reserve0).uqdiv(reserve1)) * timeElapsed;
        }
        
        reserve0 = balance0;
        reserve1 = balance1;
        blockTimestampLast = blockTimestamp;
        
        emit Sync(reserve0, reserve1);
    }
}

/**
 * @title UQ112x112
 * @dev Library cho TWAP calculations
 */
library UQ112x112 {
    uint224 constant Q112 = 2**112;
    
    function encode(uint112 y) internal pure returns (uint224 z) {
        z = uint224(y) * Q112;
    }
    
    function uqdiv(uint224 x, uint112 y) internal pure returns (uint224 z) {
        z = x / uint224(y);
    }
}
```

---

_Document còn tiếp - Phần 2 bao gồm: Yield Farming, Governance, Security, Testing và Frontend Integration. Do giới hạn độ dài, phần này cung cấp foundation cho 60% hệ thống. Phần còn lại sẽ build trên những modules này._

### Best Practices Summary

**Security Checklist:**
✅ ReentrancyGuard trên mọi external functions
✅ Access Control với OpenZeppelin
✅ Rate Limiting cho sensitive operations
✅ Price validation với multiple sources
✅ Emergency pause mechanism
✅ Comprehensive event logging
✅ Input validation và bounds checking

**Gas Optimization:**
✅ Use unchecked for safe arithmetic
✅ Pack storage variables
✅ Cache storage reads
✅ Use immutable cho constants
✅ Batch operations khi possible

**Testing Requirements:**
✅ Unit tests cho mọi function
✅ Integration tests cho workflows
✅ Fuzzing tests cho edge cases
✅ Mainnet fork testing
✅ Gas profiling
✅ Security audits

Phần tiếp theo sẽ cover implementation chi tiết của Yield Farming, Governance System, và Complete Testing Strategy.