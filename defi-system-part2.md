# Hướng Dẫn Xây Dựng Hệ Thống DeFi - Phần 2

## 7. Liquidity Pool Management

### 7.1 Multi-Asset Liquidity Pool (Balancer Style)

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

/**
 * @title WeightedPool
 * @dev Multi-asset liquidity pool với customizable weights
 */
contract WeightedPool is ERC20, BaseProtocol {
    
    struct TokenInfo {
        address token;
        uint256 weight;      // Normalized weight (sum = 1e18)
        uint256 balance;
        uint256 normalizedWeight;
        bool isActive;
    }
    
    TokenInfo[] public tokens;
    mapping(address => uint256) public tokenIndex;
    
    uint256 public constant MIN_WEIGHT = 1e16;  // 1%
    uint256 public constant MAX_WEIGHT = 99e16; // 99%
    uint256 public swapFee = 3e15; // 0.3%
    
    event PoolJoined(
        address indexed provider,
        uint256[] amountsIn,
        uint256 poolAmountOut
    );
    
    event PoolExited(
        address indexed provider,
        uint256 poolAmountIn,
        uint256[] amountsOut
    );
    
    event SwapExecuted(
        address indexed tokenIn,
        address indexed tokenOut,
        uint256 amountIn,
        uint256 amountOut
    );
    
    constructor(
        address[] memory _tokens,
        uint256[] memory _weights,
        uint256[] memory _initialBalances
    ) ERC20("Weighted Pool Token", "WPT") {
        require(_tokens.length >= 2, "Min 2 tokens");
        require(
            _tokens.length == _weights.length && 
            _tokens.length == _initialBalances.length,
            "Length mismatch"
        );
        
        uint256 totalWeight = 0;
        
        for (uint256 i = 0; i < _tokens.length; i++) {
            require(_weights[i] >= MIN_WEIGHT && _weights[i] <= MAX_WEIGHT, "Invalid weight");
            
            tokens.push(TokenInfo({
                token: _tokens[i],
                weight: _weights[i],
                balance: _initialBalances[i],
                normalizedWeight: 0, // Will calculate
                isActive: true
            }));
            
            tokenIndex[_tokens[i]] = i;
            totalWeight += _weights[i];
        }
        
        require(totalWeight == 1e18, "Weights must sum to 1e18");
        
        // Calculate normalized weights
        for (uint256 i = 0; i < tokens.length; i++) {
            tokens[i].normalizedWeight = (tokens[i].weight * 1e18) / totalWeight;
        }
    }
    
    /**
     * @dev Join pool với all tokens proportionally
     */
    function joinPool(uint256 poolAmountOut, uint256[] calldata maxAmountsIn) 
        external 
        nonReentrant 
        whenNotPaused 
    {
        uint256 poolTotal = totalSupply();
        uint256 ratio = (poolAmountOut * 1e18) / poolTotal;
        
        uint256[] memory amountsIn = new uint256[](tokens.length);
        
        for (uint256 i = 0; i < tokens.length; i++) {
            uint256 tokenAmountIn = (tokens[i].balance * ratio) / 1e18;
            require(tokenAmountIn <= maxAmountsIn[i], "Max amount exceeded");
            
            amountsIn[i] = tokenAmountIn;
            tokens[i].balance += tokenAmountIn;
            
            IERC20(tokens[i].token).transferFrom(
                msg.sender,
                address(this),
                tokenAmountIn
            );
        }
        
        _mint(msg.sender, poolAmountOut);
        
        emit PoolJoined(msg.sender, amountsIn, poolAmountOut);
    }
    
    /**
     * @dev Exit pool và withdraw all tokens proportionally
     */
    function exitPool(uint256 poolAmountIn, uint256[] calldata minAmountsOut) 
        external 
        nonReentrant 
    {
        uint256 poolTotal = totalSupply();
        uint256 ratio = (poolAmountIn * 1e18) / poolTotal;
        
        uint256[] memory amountsOut = new uint256[](tokens.length);
        
        for (uint256 i = 0; i < tokens.length; i++) {
            uint256 tokenAmountOut = (tokens[i].balance * ratio) / 1e18;
            require(tokenAmountOut >= minAmountsOut[i], "Min amount not met");
            
            amountsOut[i] = tokenAmountOut;
            tokens[i].balance -= tokenAmountOut;
            
            IERC20(tokens[i].token).transfer(msg.sender, tokenAmountOut);
        }
        
        _burn(msg.sender, poolAmountIn);
        
        emit PoolExited(msg.sender, poolAmountIn, amountsOut);
    }
    
    /**
     * @dev Swap tokens trong pool
     * Uses weighted constant product formula
     */
    function swap(
        address tokenIn,
        address tokenOut,
        uint256 amountIn,
        uint256 minAmountOut
    ) external nonReentrant whenNotPaused returns (uint256 amountOut) {
        require(tokenIn != tokenOut, "Same token");
        
        uint256 indexIn = tokenIndex[tokenIn];
        uint256 indexOut = tokenIndex[tokenOut];
        
        require(tokens[indexIn].isActive && tokens[indexOut].isActive, "Token not active");
        
        // Calculate amount out using weighted formula
        amountOut = _calcOutGivenIn(
            tokens[indexIn].balance,
            tokens[indexIn].normalizedWeight,
            tokens[indexOut].balance,
            tokens[indexOut].normalizedWeight,
            amountIn,
            swapFee
        );
        
        require(amountOut >= minAmountOut, "Slippage exceeded");
        
        // Update balances
        tokens[indexIn].balance += amountIn;
        tokens[indexOut].balance -= amountOut;
        
        // Transfer tokens
        IERC20(tokenIn).transferFrom(msg.sender, address(this), amountIn);
        IERC20(tokenOut).transfer(msg.sender, amountOut);
        
        emit SwapExecuted(tokenIn, tokenOut, amountIn, amountOut);
    }
    
    /**
     * @dev Calculate out given in (weighted formula)
     * Formula: amountOut = balanceOut * (1 - (balanceIn / (balanceIn + amountIn)) ^ (weightIn/weightOut))
     */
    function _calcOutGivenIn(
        uint256 balanceIn,
        uint256 weightIn,
        uint256 balanceOut,
        uint256 weightOut,
        uint256 amountIn,
        uint256 fee
    ) internal pure returns (uint256) {
        uint256 amountInAfterFee = amountIn * (1e18 - fee) / 1e18;
        
        uint256 weightRatio = (weightIn * 1e18) / weightOut;
        uint256 adjustedIn = balanceIn + amountInAfterFee;
        uint256 y = (balanceIn * 1e18) / adjustedIn;
        uint256 power = _pow(y, weightRatio);
        
        return balanceOut * (1e18 - power) / 1e18;
    }
    
    /**
     * @dev Power function cho weighted formula
     */
    function _pow(uint256 base, uint256 exp) internal pure returns (uint256) {
        // Simplified power function
        // Production: use proper fixed-point math library
        if (exp == 0) return 1e18;
        if (exp == 1e18) return base;
        
        uint256 result = 1e18;
        uint256 x = base;
        uint256 n = exp;
        
        while (n > 0) {
            if (n % 2 == 1) {
                result = (result * x) / 1e18;
            }
            x = (x * x) / 1e18;
            n /= 2;
        }
        
        return result;
    }
    
    /**
     * @dev Get spot price
     */
    function getSpotPrice(address tokenIn, address tokenOut) 
        external 
        view 
        returns (uint256) 
    {
        uint256 indexIn = tokenIndex[tokenIn];
        uint256 indexOut = tokenIndex[tokenOut];
        
        return _calcSpotPrice(
            tokens[indexIn].balance,
            tokens[indexIn].normalizedWeight,
            tokens[indexOut].balance,
            tokens[indexOut].normalizedWeight,
            swapFee
        );
    }
    
    function _calcSpotPrice(
        uint256 balanceIn,
        uint256 weightIn,
        uint256 balanceOut,
        uint256 weightOut,
        uint256 fee
    ) internal pure returns (uint256) {
        uint256 numer = (balanceIn * 1e18) / weightIn;
        uint256 denom = (balanceOut * 1e18) / weightOut;
        uint256 ratio = (numer * 1e18) / denom;
        uint256 scale = (1e18 * 1e18) / (1e18 - fee);
        
        return (ratio * scale) / 1e18;
    }
}
```

---

## 8. Yield Farming & Staking

### 8.1 MasterChef Style Yield Farming

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

/**
 * @title YieldFarm
 * @dev Yield farming contract với multiple pools
 */
contract YieldFarm is BaseProtocol {
    
    struct UserInfo {
        uint256 amount;        // LP tokens staked
        uint256 rewardDebt;    // Reward debt
        uint256 pendingRewards;
        uint256 lastDepositTime;
    }
    
    struct PoolInfo {
        IERC20 lpToken;
        uint256 allocPoint;      // Allocation points
        uint256 lastRewardBlock;
        uint256 accRewardPerShare;
        uint256 totalStaked;
        uint256 lockDuration;    // Minimum lock time
        bool isActive;
    }
    
    IERC20 public rewardToken;
    uint256 public rewardPerBlock;
    uint256 public totalAllocPoint;
    uint256 public startBlock;
    
    PoolInfo[] public poolInfo;
    mapping(uint256 => mapping(address => UserInfo)) public userInfo;
    
    // Bonus multiplier
    uint256 public constant BONUS_MULTIPLIER = 1;
    
    event Deposit(address indexed user, uint256 indexed pid, uint256 amount);
    event Withdraw(address indexed user, uint256 indexed pid, uint256 amount);
    event EmergencyWithdraw(address indexed user, uint256 indexed pid, uint256 amount);
    event RewardsClaimed(address indexed user, uint256 indexed pid, uint256 amount);
    
    constructor(
        IERC20 _rewardToken,
        uint256 _rewardPerBlock,
        uint256 _startBlock
    ) {
        rewardToken = _rewardToken;
        rewardPerBlock = _rewardPerBlock;
        startBlock = _startBlock;
    }
    
    /**
     * @dev Add farming pool
     */
    function add(
        uint256 _allocPoint,
        IERC20 _lpToken,
        uint256 _lockDuration,
        bool _withUpdate
    ) external onlyRole(DEFAULT_ADMIN_ROLE) {
        if (_withUpdate) {
            massUpdatePools();
        }
        
        uint256 lastRewardBlock = block.number > startBlock 
            ? block.number 
            : startBlock;
        
        totalAllocPoint += _allocPoint;
        
        poolInfo.push(PoolInfo({
            lpToken: _lpToken,
            allocPoint: _allocPoint,
            lastRewardBlock: lastRewardBlock,
            accRewardPerShare: 0,
            totalStaked: 0,
            lockDuration: _lockDuration,
            isActive: true
        }));
    }
    
    /**
     * @dev Update pool allocation
     */
    function set(
        uint256 _pid,
        uint256 _allocPoint,
        bool _withUpdate
    ) external onlyRole(DEFAULT_ADMIN_ROLE) {
        if (_withUpdate) {
            massUpdatePools();
        }
        
        totalAllocPoint = totalAllocPoint - poolInfo[_pid].allocPoint + _allocPoint;
        poolInfo[_pid].allocPoint = _allocPoint;
    }
    
    /**
     * @dev Update reward per block
     */
    function updateRewardPerBlock(uint256 _rewardPerBlock) 
        external 
        onlyRole(DEFAULT_ADMIN_ROLE) 
    {
        massUpdatePools();
        rewardPerBlock = _rewardPerBlock;
    }
    
    /**
     * @dev Get multiplier
     */
    function getMultiplier(uint256 _from, uint256 _to) 
        public 
        pure 
        returns (uint256) 
    {
        return (_to - _from) * BONUS_MULTIPLIER;
    }
    
    /**
     * @dev View pending rewards
     */
    function pendingReward(uint256 _pid, address _user) 
        external 
        view 
        returns (uint256) 
    {
        PoolInfo storage pool = poolInfo[_pid];
        UserInfo storage user = userInfo[_pid][_user];
        
        uint256 accRewardPerShare = pool.accRewardPerShare;
        uint256 lpSupply = pool.totalStaked;
        
        if (block.number > pool.lastRewardBlock && lpSupply != 0) {
            uint256 multiplier = getMultiplier(pool.lastRewardBlock, block.number);
            uint256 reward = (multiplier * rewardPerBlock * pool.allocPoint) / totalAllocPoint;
            accRewardPerShare += (reward * 1e12) / lpSupply;
        }
        
        return ((user.amount * accRewardPerShare) / 1e12) - user.rewardDebt + user.pendingRewards;
    }
    
    /**
     * @dev Mass update pools
     */
    function massUpdatePools() public {
        uint256 length = poolInfo.length;
        for (uint256 pid = 0; pid < length; ++pid) {
            updatePool(pid);
        }
    }
    
    /**
     * @dev Update pool rewards
     */
    function updatePool(uint256 _pid) public {
        PoolInfo storage pool = poolInfo[_pid];
        
        if (block.number <= pool.lastRewardBlock) {
            return;
        }
        
        uint256 lpSupply = pool.totalStaked;
        
        if (lpSupply == 0) {
            pool.lastRewardBlock = block.number;
            return;
        }
        
        uint256 multiplier = getMultiplier(pool.lastRewardBlock, block.number);
        uint256 reward = (multiplier * rewardPerBlock * pool.allocPoint) / totalAllocPoint;
        
        pool.accRewardPerShare += (reward * 1e12) / lpSupply;
        pool.lastRewardBlock = block.number;
    }
    
    /**
     * @dev Deposit LP tokens
     */
    function deposit(uint256 _pid, uint256 _amount) 
        external 
        nonReentrant 
        whenNotPaused 
    {
        PoolInfo storage pool = poolInfo[_pid];
        UserInfo storage user = userInfo[_pid][msg.sender];
        
        require(pool.isActive, "Pool not active");
        
        updatePool(_pid);
        
        // Calculate pending rewards
        if (user.amount > 0) {
            uint256 pending = ((user.amount * pool.accRewardPerShare) / 1e12) - user.rewardDebt;
            if (pending > 0) {
                user.pendingRewards += pending;
            }
        }
        
        // Transfer LP tokens
        if (_amount > 0) {
            pool.lpToken.transferFrom(msg.sender, address(this), _amount);
            user.amount += _amount;
            pool.totalStaked += _amount;
            user.lastDepositTime = block.timestamp;
        }
        
        user.rewardDebt = (user.amount * pool.accRewardPerShare) / 1e12;
        
        emit Deposit(msg.sender, _pid, _amount);
    }
    
    /**
     * @dev Withdraw LP tokens
     */
    function withdraw(uint256 _pid, uint256 _amount) 
        external 
        nonReentrant 
    {
        PoolInfo storage pool = poolInfo[_pid];
        UserInfo storage user = userInfo[_pid][msg.sender];
        
        require(user.amount >= _amount, "Insufficient balance");
        
        // Check lock duration
        require(
            block.timestamp >= user.lastDepositTime + pool.lockDuration,
            "Still locked"
        );
        
        updatePool(_pid);
        
        // Calculate pending rewards
        uint256 pending = ((user.amount * pool.accRewardPerShare) / 1e12) - user.rewardDebt;
        if (pending > 0) {
            user.pendingRewards += pending;
        }
        
        // Withdraw LP tokens
        if (_amount > 0) {
            user.amount -= _amount;
            pool.totalStaked -= _amount;
            pool.lpToken.transfer(msg.sender, _amount);
        }
        
        user.rewardDebt = (user.amount * pool.accRewardPerShare) / 1e12;
        
        emit Withdraw(msg.sender, _pid, _amount);
    }
    
    /**
     * @dev Claim rewards
     */
    function claim(uint256 _pid) external nonReentrant {
        PoolInfo storage pool = poolInfo[_pid];
        UserInfo storage user = userInfo[_pid][msg.sender];
        
        updatePool(_pid);
        
        uint256 pending = ((user.amount * pool.accRewardPerShare) / 1e12) - user.rewardDebt;
        uint256 totalReward = pending + user.pendingRewards;
        
        if (totalReward > 0) {
            user.pendingRewards = 0;
            _safeRewardTransfer(msg.sender, totalReward);
        }
        
        user.rewardDebt = (user.amount * pool.accRewardPerShare) / 1e12;
        
        emit RewardsClaimed(msg.sender, _pid, totalReward);
    }
    
    /**
     * @dev Emergency withdraw without rewards
     */
    function emergencyWithdraw(uint256 _pid) external nonReentrant {
        PoolInfo storage pool = poolInfo[_pid];
        UserInfo storage user = userInfo[_pid][msg.sender];
        
        uint256 amount = user.amount;
        
        user.amount = 0;
        user.rewardDebt = 0;
        user.pendingRewards = 0;
        
        pool.totalStaked -= amount;
        pool.lpToken.transfer(msg.sender, amount);
        
        emit EmergencyWithdraw(msg.sender, _pid, amount);
    }
    
    /**
     * @dev Safe reward transfer
     */
    function _safeRewardTransfer(address _to, uint256 _amount) internal {
        uint256 rewardBal = rewardToken.balanceOf(address(this));
        
        if (_amount > rewardBal) {
            rewardToken.transfer(_to, rewardBal);
        } else {
            rewardToken.transfer(_to, _amount);
        }
    }
}
```

### 8.2 Single Asset Staking với Timelock

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

/**
 * @title StakingPool
 * @dev Single asset staking với flexible/locked options
 */
contract StakingPool is BaseProtocol {
    
    struct StakeInfo {
        uint256 amount;
        uint256 startTime;
        uint256 lockDuration;
        uint256 rewardDebt;
        bool isFlexible;
    }
    
    struct LockTier {
        uint256 duration;
        uint256 multiplier; // Reward multiplier (100 = 1x, 200 = 2x)
        bool isActive;
    }
    
    IERC20 public stakingToken;
    IERC20 public rewardToken;
    
    mapping(address => StakeInfo[]) public userStakes;
    LockTier[] public lockTiers;
    
    uint256 public rewardRate = 1e16; // 1% per year base
    uint256 public totalStaked;
    uint256 public constant YEAR = 365 days;
    
    event Staked(
        address indexed user,
        uint256 indexed stakeId,
        uint256 amount,
        uint256 lockDuration
    );
    
    event Unstaked(
        address indexed user,
        uint256 indexed stakeId,
        uint256 amount,
        uint256 reward
    );
    
    constructor(
        address _stakingToken,
        address _rewardToken
    ) {
        stakingToken = IERC20(_stakingToken);
        rewardToken = IERC20(_rewardToken);
        
        // Initialize lock tiers
        lockTiers.push(LockTier(0, 100, true));           // Flexible: 1x
        lockTiers.push(LockTier(30 days, 120, true));     // 30 days: 1.2x
        lockTiers.push(LockTier(90 days, 150, true));     // 90 days: 1.5x
        lockTiers.push(LockTier(180 days, 200, true));    // 180 days: 2x
        lockTiers.push(LockTier(365 days, 300, true));    // 365 days: 3x
    }
    
    /**
     * @dev Stake tokens
     */
    function stake(uint256 amount, uint256 lockTierId) 
        external 
        nonReentrant 
        whenNotPaused 
    {
        require(amount > 0, "Cannot stake 0");
        require(lockTierId < lockTiers.length, "Invalid tier");
        require(lockTiers[lockTierId].isActive, "Tier not active");
        
        LockTier memory tier = lockTiers[lockTierId];
        
        // Transfer tokens
        stakingToken.transferFrom(msg.sender, address(this), amount);
        
        // Create stake
        userStakes[msg.sender].push(StakeInfo({
            amount: amount,
            startTime: block.timestamp,
            lockDuration: tier.duration,
            rewardDebt: 0,
            isFlexible: tier.duration == 0
        }));
        
        totalStaked += amount;
        
        emit Staked(
            msg.sender,
            userStakes[msg.sender].length - 1,
            amount,
            tier.duration
        );
    }
    
    /**
     * @dev Unstake tokens và claim rewards
     */
    function unstake(uint256 stakeId) external nonReentrant {
        require(stakeId < userStakes[msg.sender].length, "Invalid stake ID");
        
        StakeInfo storage stakeInfo = userStakes[msg.sender][stakeId];
        require(stakeInfo.amount > 0, "Already unstaked");
        
        // Check lock period
        if (!stakeInfo.isFlexible) {
            require(
                block.timestamp >= stakeInfo.startTime + stakeInfo.lockDuration,
                "Still locked"
            );
        }
        
        // Calculate rewards
        uint256 reward = _calculateReward(msg.sender, stakeId);
        uint256 amount = stakeInfo.amount;
        
        // Update state
        stakeInfo.amount = 0;
        totalStaked -= amount;
        
        // Transfer tokens
        stakingToken.transfer(msg.sender, amount);
        
        if (reward > 0) {
            rewardToken.transfer(msg.sender, reward);
        }
        
        emit Unstaked(msg.sender, stakeId, amount, reward);
    }
    
    /**
     * @dev Calculate pending rewards
     */
    function pendingRewards(address user, uint256 stakeId) 
        external 
        view 
        returns (uint256) 
    {
        return _calculateReward(user, stakeId);
    }
    
    /**
     * @dev Internal reward calculation
     */
    function _calculateReward(address user, uint256 stakeId) 
        internal 
        view 
        returns (uint256) 
    {
        StakeInfo storage stakeInfo = userStakes[user][stakeId];
        
        if (stakeInfo.amount == 0) return 0;
        
        uint256 stakingDuration = block.timestamp - stakeInfo.startTime;
        
        // Find multiplier
        uint256 multiplier = 100; // Default 1x
        
        for (uint256 i = 0; i < lockTiers.length; i++) {
            if (lockTiers[i].duration == stakeInfo.lockDuration) {
                multiplier = lockTiers[i].multiplier;
                break;
            }
        }
        
        // Calculate reward: amount * rate * duration * multiplier / YEAR / 100
        uint256 reward = (stakeInfo.amount * rewardRate * stakingDuration * multiplier) 
                        / YEAR 
                        / 10000;
        
        return reward - stakeInfo.rewardDebt;
    }
    
    /**
     * @dev Get all stakes for user
     */
    function getUserStakes(address user) 
        external 
        view 
        returns (StakeInfo[] memory) 
    {
        return userStakes[user];
    }
    
    /**
     * @dev Admin: Add lock tier
     */
    function addLockTier(uint256 duration, uint256 multiplier) 
        external 
        onlyRole(DEFAULT_ADMIN_ROLE) 
    {
        lockTiers.push(LockTier(duration, multiplier, true));
    }
    
    /**
     * @dev Admin: Update reward rate
     */
    function updateRewardRate(uint256 newRate) 
        external 
        onlyRole(DEFAULT_ADMIN_ROLE) 
    {
        rewardRate = newRate;
    }
}
```

---

## 9. Governance System

### 9.1 Governance Token với Voting Power

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

import "@openzeppelin/contracts/token/ERC20/extensions/ERC20Votes.sol";
import "@openzeppelin/contracts/token/ERC20/extensions/ERC20Permit.sol";

/**
 * @title GovernanceToken
 * @dev Governance token với voting power delegation
 */
contract GovernanceToken is ERC20, ERC20Votes, ERC20Permit, AccessControl {
    
    bytes32 public constant MINTER_ROLE = keccak256("MINTER_ROLE");
    
    constructor() 
        ERC20("Governance Token", "GOV") 
        ERC20Permit("Governance Token") 
    {
        _grantRole(DEFAULT_ADMIN_ROLE, msg.sender);
        _grantRole(MINTER_ROLE, msg.sender);
    }
    
    function mint(address to, uint256 amount) external onlyRole(MINTER_ROLE) {
        _mint(to, amount);
    }
    
    // Required overrides
    function _afterTokenTransfer(
        address from,
        address to,
        uint256 amount
    ) internal override(ERC20, ERC20Votes) {
        super._afterTokenTransfer(from, to, amount);
    }
    
    function _mint(address to, uint256 amount) 
        internal 
        override(ERC20, ERC20Votes) 
    {
        super._mint(to, amount);
    }
    
    function _burn(address account, uint256 amount) 
        internal 
        override(ERC20, ERC20Votes) 
    {
        super._burn(account, amount);
    }
}
```

### 9.2 Governor Contract

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

/**
 * @title Governor
 * @dev On-chain governance contract
 */
contract Governor is BaseProtocol {
    
    enum ProposalState {
        Pending,
        Active,
        Canceled,
        Defeated,
        Succeeded,
        Queued,
        Expired,
        Executed
    }
    
    struct Proposal {
        uint256 id;
        address proposer;
        string description;
        uint256 startBlock;
        uint256 endBlock;
        uint256 forVotes;
        uint256 againstVotes;
        uint256 abstainVotes;
        bool executed;
        bool canceled;
        address[] targets;
        uint256[] values;
        bytes[] calldatas;
    }
    
    ERC20Votes public governanceToken;
    TimelockController public timelock;
    
    uint256 public proposalCount;
    mapping(uint256 => Proposal) public proposals;
    mapping(uint256 => mapping(address => bool)) public hasVoted;
    mapping(uint256 => mapping(address => uint256)) public votes;
    
    uint256 public votingDelay = 1 days;
    uint256 public votingPeriod = 7 days;
    uint256 public proposalThreshold = 100_000 * 1e18; // 100k tokens
    uint256 public quorum = 4_00; // 4%
    
    event ProposalCreated(
        uint256 indexed proposalId,
        address indexed proposer,
        string description
    );
    
    event VoteCast(
        address indexed voter,
        uint256 indexed proposalId,
        uint8 support,
        uint256 votes
    );
    
    event ProposalExecuted(uint256 indexed proposalId);
    event ProposalCanceled(uint256 indexed proposalId);
    
    constructor(
        address _governanceToken,
        address _timelock
    ) {
        governanceToken = ERC20Votes(_governanceToken);
        timelock = TimelockController(payable(_timelock));
    }
    
    /**
     * @dev Create proposal
     */
    function propose(
        address[] memory targets,
        uint256[] memory values,
        bytes[] memory calldatas,
        string memory description
    ) external returns (uint256) {
        require(
            governanceToken.getPastVotes(msg.sender, block.number - 1) >= proposalThreshold,
            "Governor: proposer votes below threshold"
        );
        
        require(targets.length > 0, "Governor: empty proposal");
        require(
            targets.length == values.length && 
            targets.length == calldatas.length,
            "Governor: length mismatch"
        );
        
        uint256 proposalId = ++proposalCount;
        
        proposals[proposalId] = Proposal({
            id: proposalId,
            proposer: msg.sender,
            description: description,
            startBlock: block.number + votingDelay,
            endBlock: block.number + votingDelay + votingPeriod,
            forVotes: 0,
            againstVotes: 0,
            abstainVotes: 0,
            executed: false,
            canceled: false,
            targets: targets,
            values: values,
            calldatas: calldatas
        });
        
        emit ProposalCreated(proposalId, msg.sender, description);
        
        return proposalId;
    }
    
    /**
     * @dev Cast vote
     * @param support 0 = against, 1 = for, 2 = abstain
     */
    function castVote(uint256 proposalId, uint8 support) 
        external 
        returns (uint256) 
    {
        return _castVote(msg.sender, proposalId, support);
    }
    
    /**
     * @dev Internal vote casting
     */
    function _castVote(
        address voter,
        uint256 proposalId,
        uint8 support
    ) internal returns (uint256) {
        require(state(proposalId) == ProposalState.Active, "Governor: voting closed");
        require(!hasVoted[proposalId][voter], "Governor: already voted");
        
        uint256 weight = governanceToken.getPastVotes(
            voter,
            proposals[proposalId].startBlock
        );
        
        require(weight > 0, "Governor: no voting power");
        
        hasVoted[proposalId][voter] = true;
        votes[proposalId][voter] = weight;
        
        if (support == 0) {
            proposals[proposalId].againstVotes += weight;
        } else if (support == 1) {
            proposals[proposalId].forVotes += weight;
        } else if (support == 2) {
            proposals[proposalId].abstainVotes += weight;
        } else {
            revert("Governor: invalid vote type");
        }
        
        emit VoteCast(voter, proposalId, support, weight);
        
        return weight;
    }
    
    /**
     * @dev Execute proposal
     */
    function execute(uint256 proposalId) external payable {
        require(
            state(proposalId) == ProposalState.Succeeded,
            "Governor: proposal not succeeded"
        );
        
        Proposal storage proposal = proposals[proposalId];
        proposal.executed = true;
        
        // Execute through timelock
        for (uint256 i = 0; i < proposal.targets.length; i++) {
            timelock.execute(
                proposal.targets[i],
                proposal.values[i],
                proposal.calldatas[i]
            );
        }
        
        emit ProposalExecuted(proposalId);
    }
    
    /**
     * @dev Cancel proposal
     */
    function cancel(uint256 proposalId) external {
        Proposal storage proposal = proposals[proposalId];
        
        require(
            msg.sender == proposal.proposer ||
            governanceToken.getPastVotes(proposal.proposer, block.number - 1) < proposalThreshold,
            "Governor: cannot cancel"
        );
        
        require(state(proposalId) != ProposalState.Executed, "Governor: already executed");
        
        proposal.canceled = true;
        
        emit ProposalCanceled(proposalId);
    }
    
    /**
     * @dev Get proposal state
     */
    function state(uint256 proposalId) public view returns (ProposalState) {
        Proposal storage proposal = proposals[proposalId];
        
        if (proposal.canceled) {
            return ProposalState.Canceled;
        }
        
        if (proposal.executed) {
            return ProposalState.Executed;
        }
        
        if (block.number <= proposal.startBlock) {
            return ProposalState.Pending;
        }
        
        if (block.number <= proposal.endBlock) {
            return ProposalState.Active;
        }
        
        // Check if succeeded
        uint256 totalVotes = proposal.forVotes + proposal.againstVotes + proposal.abstainVotes;
        uint256 totalSupply = governanceToken.getPastTotalSupply(proposal.endBlock);
        
        // Check quorum
        if (totalVotes < (totalSupply * quorum) / 10000) {
            return ProposalState.Defeated;
        }
        
        // Check majority
        if (proposal.forVotes > proposal.againstVotes) {
            return ProposalState.Succeeded;
        } else {
            return ProposalState.Defeated;
        }
    }
    
    /**
     * @dev Get proposal details
     */
    function getProposal(uint256 proposalId) 
        external 
        view 
        returns (
            address proposer,
            string memory description,
            uint256 forVotes,
            uint256 againstVotes,
            uint256 abstainVotes,
            ProposalState currentState
        ) 
    {
        Proposal storage proposal = proposals[proposalId];
        
        return (
            proposal.proposer,
            proposal.description,
            proposal.forVotes,
            proposal.againstVotes,
            proposal.abstainVotes,
            state(proposalId)
        );
    }
}
```

---

## 10. Security Implementation

### 10.1 Emergency Pause System

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

/**
 * @title EmergencyGuard
 * @dev Centralized emergency pause system
 */
contract EmergencyGuard is AccessControl {
    
    bytes32 public constant GUARDIAN_ROLE = keccak256("GUARDIAN_ROLE");
    
    bool public globalPause;
    mapping(address => bool) public contractPaused;
    
    event GlobalPauseActivated(address indexed by);
    event GlobalPauseDeactivated(address indexed by);
    event ContractPaused(address indexed contractAddr, address indexed by);
    event ContractUnpaused(address indexed contractAddr, address indexed by);
    
    constructor() {
        _grantRole(DEFAULT_ADMIN_ROLE, msg.sender);
        _grantRole(GUARDIAN_ROLE, msg.sender);
    }
    
    function activateGlobalPause() external onlyRole(GUARDIAN_ROLE) {
        globalPause = true;
        emit GlobalPauseActivated(msg.sender);
    }
    
    function deactivateGlobalPause() external onlyRole(DEFAULT_ADMIN_ROLE) {
        globalPause = false;
        emit GlobalPauseDeactivated(msg.sender);
    }
    
    function pauseContract(address contractAddr) external onlyRole(GUARDIAN_ROLE) {
        contractPaused[contractAddr] = true;
        emit ContractPaused(contractAddr, msg.sender);
    }
    
    function unpauseContract(address contractAddr) external onlyRole(DEFAULT_ADMIN_ROLE) {
        contractPaused[contractAddr] = false;
        emit ContractUnpaused(contractAddr, msg.sender);
    }
    
    function isPaused(address contractAddr) external view returns (bool) {
        return globalPause || contractPaused[contractAddr];
    }
}
```

### 10.2 Circuit Breaker cho Price Volatility

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

/**
 * @title CircuitBreaker
 * @dev Circuit breaker cho abnormal price movements
 */
contract CircuitBreaker {
    
    struct PriceCheck {
        uint256 lastPrice;
        uint256 lastUpdateTime;
        uint256 updateCount;
    }
    
    mapping(address => PriceCheck) public priceChecks;
    
    uint256 public constant MAX_PRICE_DEVIATION = 1000; // 10%
    uint256 public constant UPDATE_COOLDOWN = 5 minutes;
    uint256 public constant MAX_UPDATES_PER_HOUR = 10;
    
    bool public circuitBreakerTripped;
    uint256 public tripTimestamp;
    uint256 public constant RECOVERY_TIME = 1 hours;
    
    event CircuitBreakerTripped(address indexed asset, string reason);
    event CircuitBreakerReset();
    
    modifier circuitBreakerCheck() {
        require(!isTripped(), "Circuit breaker active");
        _;
    }
    
    function validatePrice(
        address asset,
        uint256 newPrice
    ) external returns (bool) {
        if (circuitBreakerTripped) {
            return false;
        }
        
        PriceCheck storage check = priceChecks[asset];
        
        // First price update
        if (check.lastPrice == 0) {
            check.lastPrice = newPrice;
            check.lastUpdateTime = block.timestamp;
            return true;
        }
        
        // Check update frequency
        if (block.timestamp < check.lastUpdateTime + UPDATE_COOLDOWN) {
            check.updateCount++;
            
            if (check.updateCount > MAX_UPDATES_PER_HOUR) {
                _tripCircuitBreaker(asset, "Too many updates");
                return false;
            }
        } else {
            check.updateCount = 0;
        }
        
        // Check price deviation
        uint256 deviation;
        if (newPrice > check.lastPrice) {
            deviation = ((newPrice - check.lastPrice) * 10000) / check.lastPrice;
        } else {
            deviation = ((check.lastPrice - newPrice) * 10000) / check.lastPrice;
        }
        
        if (deviation > MAX_PRICE_DEVIATION) {
            _tripCircuitBreaker(asset, "Price deviation too high");
            return false;
        }
        
        // Update state
        check.lastPrice = newPrice;
        check.lastUpdateTime = block.timestamp;
        
        return true;
    }
    
    function _tripCircuitBreaker(address asset, string memory reason) internal {
        circuitBreakerTripped = true;
        tripTimestamp = block.timestamp;
        
        emit CircuitBreakerTripped(asset, reason);
    }
    
    function resetCircuitBreaker() external {
        require(
            block.timestamp >= tripTimestamp + RECOVERY_TIME,
            "Recovery time not met"
        );
        
        circuitBreakerTripped = false;
        emit CircuitBreakerReset();
    }
    
    function isTripped() public view returns (bool) {
        if (!circuitBreakerTripped) {
            return false;
        }
        
        // Auto-reset after recovery time
        return block.timestamp < tripTimestamp + RECOVERY_TIME;
    }
}
```

---

_Phần 2 này bao gồm các module quan trọng: Liquidity Management, Yield Farming, Governance, và Security. Phần 3 sẽ cover Testing, Gas Optimization, và Frontend Integration._