<!-- gully-header:start (generated: gully-labs/.github brand/readme, do not edit by hand) -->
<a href="https://gullychain.xyz">
  <picture>
    <source media="(prefers-color-scheme: dark) and (max-width: 600px)" srcset="https://raw.githubusercontent.com/gully-labs/.github/main/brand/readme/banners/v3-staker-dark-narrow.svg">
    <source media="(max-width: 600px)" srcset="https://raw.githubusercontent.com/gully-labs/.github/main/brand/readme/banners/v3-staker-light-narrow.svg">
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/gully-labs/.github/main/brand/readme/banners/v3-staker-dark.svg">
    <img alt="Gully Chain: v3-staker. Liquidity mining for Gully Swap. The liquidity mining contract for Gully Swap pools." src="https://raw.githubusercontent.com/gully-labs/.github/main/brand/readme/banners/v3-staker-light.svg" width="100%">
  </picture>
</a>

<p align="center">
  <a href="https://gullychain.xyz"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/gully-labs/.github/main/brand/readme/buttons/chain/site-dark.svg"><img alt="Website: gullychain.xyz" src="https://raw.githubusercontent.com/gully-labs/.github/main/brand/readme/buttons/chain/site-light.svg" height="40"></picture></a>
  <a href="https://docs.gullychain.xyz"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/gully-labs/.github/main/brand/readme/buttons/chain/docs-dark.svg"><img alt="Docs" src="https://raw.githubusercontent.com/gully-labs/.github/main/brand/readme/buttons/chain/docs-light.svg" height="40"></picture></a>
  <a href="https://testnet.gullyscan.xyz"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/gully-labs/.github/main/brand/readme/buttons/chain/explorer-dark.svg"><img alt="Gully Chain Testnet explorer" src="https://raw.githubusercontent.com/gully-labs/.github/main/brand/readme/buttons/chain/explorer-light.svg" height="40"></picture></a>
  <a href="https://x.com/Gully_Chain"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/gully-labs/.github/main/brand/readme/buttons/chain/x-dark.svg"><img alt="Gully Chain on X" src="https://raw.githubusercontent.com/gully-labs/.github/main/brand/readme/buttons/chain/x-light.svg" height="40"></picture></a>
  <a href="https://t.me/GullyChain"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/gully-labs/.github/main/brand/readme/buttons/chain/news-dark.svg"><img alt="Gully Chain news on Telegram" src="https://raw.githubusercontent.com/gully-labs/.github/main/brand/readme/buttons/chain/news-light.svg" height="40"></picture></a>
  <a href="https://discord.com/invite/tY2ErsNNBp"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/gully-labs/.github/main/brand/readme/buttons/chain/discord-dark.svg"><img alt="Gully Chain on Discord" src="https://raw.githubusercontent.com/gully-labs/.github/main/brand/readme/buttons/chain/discord-light.svg" height="40"></picture></a>
  <a href="https://github.com/gully-labs"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/gully-labs/.github/main/brand/readme/buttons/chain/github-dark.svg"><img alt="Gully Labs on GitHub" src="https://raw.githubusercontent.com/gully-labs/.github/main/brand/readme/buttons/chain/github-light.svg" height="40"></picture></a>
</p>

<p align="center"><sub>A Gully Chain fork of <a href="https://github.com/Uniswap/v3-staker">Uniswap/v3-staker</a>, maintained by <a href="https://gullylabs.xyz">Gully Labs</a>. Used under its GPL-3.0 licence; the upstream LICENSE, copyright and attribution notices are kept unchanged. The upstream README follows below as published. Not affiliated with or endorsed by Uniswap.</sub></p>

---
<!-- gully-header:end -->

# uniswap-v3-staker

This is the canonical staking contract designed for [Uniswap V3](https://github.com/Uniswap/uniswap-v3-core).

## Deployments

Note that the v1.0.0 release is susceptible to a [high-difficulty, never-exploited vulnerability](https://github.com/Uniswap/v3-staker/issues/219). For this reason, please use the v1.0.2 release, deployed and verified on Etherscan:

| Network          | Explorer                                                                                 |
| ---------------- | ---------------------------------------------------------------------------------------- |
| Mainnet          | <https://etherscan.io/address/0xe34139463bA50bD61336E0c446Bd8C0867c6fE65>                  |
| Arbitrum One     | <https://arbiscan.io/address/0xe34139463bA50bD61336E0c446Bd8C0867c6fE65>                   |
| Optimism         | <https://optimistic.etherscan.io/address/0xe34139463bA50bD61336E0c446Bd8C0867c6fE65>       |
| Base | <https://basescan.org/address/0x42be4d6527829fefa1493e1fb9f3676d2425c3c1> |

⚠️DEPRECATED⚠️: For historical verification purposes only, the staker at tag v1.0.0 was deployed at the address: `0x1f98407aaB862CdDeF78Ed252D6f557aA5b0f00d`

## Links

- [Contract Design](docs/Design.md)

## Development and Testing

```sh
yarn
yarn test
```

## Gas Snapshots

```sh
# if gas snapshots need to be updated
$ UPDATE_SNAPSHOT=1 yarn test
```

## Contract Sizing

```sh
yarn size-contracts
```


<!-- gully-footer:start -->
---

<p align="center">
  <a href="https://gullylabs.xyz">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset=".github/assets/gully-labs-powered-by-dark.svg">
      <img alt="Powered by Gully Labs" src=".github/assets/gully-labs-powered-by-light.svg" width="256" height="88">
    </picture>
  </a>
</p>
<!-- gully-footer:end -->
