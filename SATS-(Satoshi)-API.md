# Solidity API

## Satoshi

Implements a vault for tBTC token where 1 tBTC equals 1e8 SATS (Satoshis).
This contract allows depositing and withdrawing tBTC in a way that represents these transactions in SATS, managing the conversion and keeping track of the net flow of tBTC within the contract.

### InvalidAddress

```solidity
error InvalidAddress()
```

### netFlow

```solidity
uint256 netFlow
```

The net flow of tBTC tokens within the contract.

### SAT

```solidity
uint256 SAT
```

### WAD

```solidity
uint256 WAD
```

### validAddress

```solidity
modifier validAddress(address _address)
```

### constructor

```solidity
constructor(contract ERC20 _tBTC, string _name, string _symbol) public
```

_Initializes the Satoshi vault contract with tBTC as the underlying asset._

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| _tBTC | contract ERC20 | The ERC20 token address of tBTC to be used as the underlying asset. |
| _name | string | The name of the vault token. |
| _symbol | string | The symbol of the vault token. |

### totalAssets

```solidity
function totalAssets() public view returns (uint256)
```

Calculates the total assets under management in tBTC.

#### Return Values

| Name | Type | Description |
| ---- | ---- | ----------- |
| [0] | uint256 | The total amount of tBTC managed by the vault. |

### deposit

```solidity
function deposit(uint256 assets, address receiver) public returns (uint256 shares)
```

Deposits tBTC into the vault in exchange for vault shares.

_Overrides the deposit function of ERC4626 to include reentrancy protection._

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| assets | uint256 | The amount of tBTC to deposit. |
| receiver | address | The address to receive the vault shares. |

#### Return Values

| Name | Type | Description |
| ---- | ---- | ----------- |
| shares | uint256 | The amount of vault shares issued for the deposit. |

### mint

```solidity
function mint(uint256 shares, address receiver) public returns (uint256 assets)
```

Mints vault shares in exchange for tBTC.

_Overrides the mint function of ERC4626 to include reentrancy protection._

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| shares | uint256 | The amount of shares to mint. |
| receiver | address | The address to receive the minted shares. |

#### Return Values

| Name | Type | Description |
| ---- | ---- | ----------- |
| assets | uint256 | The amount of tBTC used to mint the shares. |

### withdraw

```solidity
function withdraw(uint256 assets, address receiver, address owner) public returns (uint256 shares)
```

Withdraws tBTC from the vault in exchange for vault shares.

_Overrides the withdraw function of ERC4626 to include reentrancy protection._

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| assets | uint256 | The amount of tBTC to withdraw. |
| receiver | address | The address to receive the tBTC. |
| owner | address | The address owning the shares being withdrawn. |

#### Return Values

| Name | Type | Description |
| ---- | ---- | ----------- |
| shares | uint256 | The amount of vault shares burned for the withdrawal. |

### redeem

```solidity
function redeem(uint256 shares, address receiver, address owner) public returns (uint256 assets)
```

Redeems vault shares in exchange for tBTC.

_Overrides the redeem function of ERC4626 to include reentrancy protection._

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| shares | uint256 | The amount of shares to redeem. |
| receiver | address | The address to receive the tBTC. |
| owner | address | The address owning the shares being redeemed. |

#### Return Values

| Name | Type | Description |
| ---- | ---- | ----------- |
| assets | uint256 | The amount of tBTC given in exchange for the shares. |

### convertToShares

```solidity
function convertToShares(uint256 assets) public view returns (uint256)
```

Converts a specific amount of tBTC to its equivalent amount in vault shares.

_Provides an optimized gas calculation for share conversion._

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| assets | uint256 | The amount of tBTC to be converted. |

#### Return Values

| Name | Type | Description |
| ---- | ---- | ----------- |
| [0] | uint256 | The equivalent amount of shares. |

### convertToAssets

```solidity
function convertToAssets(uint256 shares) public view returns (uint256)
```

Converts a specific amount of shares to its equivalent amount in tBTC.

_Provides an optimized gas calculation for asset conversion._

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| shares | uint256 | The amount of shares to be converted. |

#### Return Values

| Name | Type | Description |
| ---- | ---- | ----------- |
| [0] | uint256 | The equivalent amount of tBTC. |

### previewMint

```solidity
function previewMint(uint256 shares) public view returns (uint256)
```

Calculates the amount of tBTC that would be obtained by minting a specific amount of shares.

_Provides an optimized gas calculation for mint preview._

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| shares | uint256 | The amount of shares to be minted. |

#### Return Values

| Name | Type | Description |
| ---- | ---- | ----------- |
| [0] | uint256 | The equivalent amount of tBTC that would be obtained. |

### previewWithdraw

```solidity
function previewWithdraw(uint256 assets) public view returns (uint256)
```

Calculates the amount of shares that would be needed to withdraw a specific amount of tBTC.

_Provides an optimized gas calculation for withdraw preview._

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| assets | uint256 | The amount of tBTC to be withdrawn. |

#### Return Values

| Name | Type | Description |
| ---- | ---- | ----------- |
| [0] | uint256 | The equivalent amount of shares needed. |

### beforeWithdraw

```solidity
function beforeWithdraw(uint256 assets, uint256) internal
```

_Adjusts the netFlow variable upon withdrawal._

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| assets | uint256 | The amount of tBTC being withdrawn. |
|  | uint256 |  |

### afterDeposit

```solidity
function afterDeposit(uint256 assets, uint256) internal
```

_Adjusts the netFlow variable upon deposit._

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| assets | uint256 | The amount of tBTC being deposited. |
|  | uint256 |  |

### pricePerShare

```solidity
function pricePerShare() public view returns (uint256)
```

Returns the current price per share in terms of tBTC.

#### Return Values

| Name | Type | Description |
| ---- | ---- | ----------- |
| [0] | uint256 | The price of one vault share in tBTC. |

### _validAddress

```solidity
function _validAddress(address _address) internal pure
```

