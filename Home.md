Welcome to the Satoshi wiki!

Implements a vault for tBTC token where 1 tBTC equals 1e8 SATS (Satoshis). This contract allows depositing and withdrawing tBTC in a way that represents these transactions in SATS, managing the conversion and keeping track of the net flow of tBTC within the contract. 
You view detail API of [SATS (Satoshi) Contracts](https://github.com/satsDAO/Satoshi/wiki/SATS-(Satoshi)-API))

## Instructions to Mint SATS on Base

1. **Approve tBTC**

    Go to tBTC contract: [tBTC Contract](https://basescan.org/address/0x236aa50979d5f3de3bd1eeb40e81137f22ab794b#writeProxyContract)

    - Function: `Approve / increaseAllowance`
    - Spender: `0x9d36F8f62347538440a212e9162f534f797542df` (SATS contract address)
    - Amount: `1` (use decimal tools to add 1e18)

2. **Mint SATS**

    Go to SATS contract: [SATS Contract](https://basescan.org/address/0x9d36f8f62347538440a212e9162f534f797542df#writeContract)

    - Function: `deposit`
    - Assets: `1` (amount in tBTC, add 1e18 decimals)
    - Receiver:  <<= Your wallet address >>

3. **Withdraw tBTC**

    Go to SATS contract: [SATS Contract](https://basescan.org/address/0x9d36f8f62347538440a212e9162f534f797542df#writeContract)

    - Function: `withdraw`
    - Assets: `1` (amount in tBTC, add 1e18 decimals)
    - Receiver:  <<= Your wallet address >>
    - Owner:  <<= Your wallet address >>


## Deployments

```sh
➜ node bin/deploy.js --network=sepolia
[network] sepolia
[wallet] deployer: 0x07DC7797CbAA6bBC42b28CE4352DB7A323b7cA1b
{
  network: 'sepolia',
  tBTCAddress: '0x517f2982701695D4E52f1ECFBEf3ba31Df470161',
  deployer: '0x07DC7797CbAA6bBC42b28CE4352DB7A323b7cA1b'
}
Deploy Satoshi Factory and Satoshi contracts on sepolia using deployer 0x07DC7797CbAA6bBC42b28CE4352DB7A323b7cA1b and salt 0x6272696e67205361746f73686920686f6d650000000000000000000000000000? (y/n) y
[contract] SatoshiFactory: 0x6502798FFb1a47e6795cd91D11950E7C519F578f
[contract] Satoshi: 0x9d36F8f62347538440a212e9162f534f797542df

➜ node bin/deploy.js --network=optimism
[network] optimism
[wallet] deployer: 0x07DC7797CbAA6bBC42b28CE4352DB7A323b7cA1b
{
  network: 'optimism',
  tBTCAddress: '0x6c84a8f1c29108f47a79964b5fe888d4f4d0de40',
  deployer: '0x07DC7797CbAA6bBC42b28CE4352DB7A323b7cA1b'
}
Deploy Satoshi Factory and Satoshi contracts on optimism using deployer 0x07DC7797CbAA6bBC42b28CE4352DB7A323b7cA1b and salt 0x6272696e67205361746f73686920686f6d650000000000000000000000000000? (y/n) y
[contract] SatoshiFactory: 0x6502798FFb1a47e6795cd91D11950E7C519F578f
[contract] Satoshi: 0x9d36F8f62347538440a212e9162f534f797542df

➜ node bin/deploy.js --network=base
[network] base
[wallet] deployer: 0x07DC7797CbAA6bBC42b28CE4352DB7A323b7cA1b
{
  network: 'base',
  tBTCAddress: '0x236aa50979D5f3De3Bd1Eeb40E81137F22ab794b',
  deployer: '0x07DC7797CbAA6bBC42b28CE4352DB7A323b7cA1b'
}
Deploy Satoshi Factory and Satoshi contracts on base using deployer 0x07DC7797CbAA6bBC42b28CE4352DB7A323b7cA1b and salt 0x6272696e67205361746f73686920686f6d650000000000000000000000000000? (y/n) y
[contract] SatoshiFactory: 0x6502798FFb1a47e6795cd91D11950E7C519F578f
[contract] Satoshi: 0x9d36F8f62347538440a212e9162f534f797542df

➜ node bin/deploy.js --network=arbitrum
[network] arbitrum
[wallet] deployer: 0x07DC7797CbAA6bBC42b28CE4352DB7A323b7cA1b
{
  network: 'arbitrum',
  tBTCAddress: '0x6c84a8f1c29108f47a79964b5fe888d4f4d0de40',
  deployer: '0x07DC7797CbAA6bBC42b28CE4352DB7A323b7cA1b'
}
Deploy Satoshi Factory and Satoshi contracts on arbitrum using deployer 0x07DC7797CbAA6bBC42b28CE4352DB7A323b7cA1b and salt 0x6272696e67205361746f73686920686f6d650000000000000000000000000000? (y/n) y
[contract] SatoshiFactory: 0x6502798FFb1a47e6795cd91D11950E7C519F578f
[contract] Satoshi: 0x9d36F8f62347538440a212e9162f534f797542df

➜ node bin/deploy.js --network=polygon
[network] polygon
[wallet] deployer: 0x07DC7797CbAA6bBC42b28CE4352DB7A323b7cA1b
{
  network: 'polygon',
  tBTCAddress: '0x236aa50979D5f3De3Bd1Eeb40E81137F22ab794b',
  deployer: '0x07DC7797CbAA6bBC42b28CE4352DB7A323b7cA1b'
}
Deploy Satoshi Factory and Satoshi contracts on polygon using deployer 0x07DC7797CbAA6bBC42b28CE4352DB7A323b7cA1b and salt 0x6272696e67205361746f73686920686f6d650000000000000000000000000000? (y/n) y
[contract] SatoshiFactory: 0x6502798FFb1a47e6795cd91D11950E7C519F578f
[contract] Satoshi: 0x9d36F8f62347538440a212e9162f534f797542df

➜ node bin/deploy.js --network=mainnet
[network] mainnet
[wallet] deployer: 0x07DC7797CbAA6bBC42b28CE4352DB7A323b7cA1b
{
  network: 'mainnet',
  tBTCAddress: '0x18084fba666a33d37592fa2633fd49a74dd93a88',
  deployer: '0x07DC7797CbAA6bBC42b28CE4352DB7A323b7cA1b'
}
Deploy Satoshi Factory and Satoshi contracts on mainnet using deployer 0x07DC7797CbAA6bBC42b28CE4352DB7A323b7cA1b and salt 0x6272696e67205361746f73686920686f6d650000000000000000000000000000? (y/n) y
[contract] SatoshiFactory: 0x6502798FFb1a47e6795cd91D11950E7C519F578f
[contract] Satoshi: 0x9d36F8f62347538440a212e9162f534f797542df
```
