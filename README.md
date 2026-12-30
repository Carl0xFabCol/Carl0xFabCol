![Carlos Fabregat Collado, full-stack Web3 developer: Solidity, TypeScript, Ethereum](assets/banner.jpg)

I've used DeFi protocols since 2021. Now I build Ethereum apps, from the contracts that settle trades to the interfaces people use to sign them.

Based in Spain · Open to Web3 roles · [Portfolio](https://carl0xfabcol.github.io/micuarto/?lang=en) · [LinkedIn](https://www.linkedin.com/in/carlosfabregat/)

## Hypermarket

[![Hypermarket landing page: every collection finds its market](assets/market.jpg)](https://hypermarket-sepolia.vercel.app/)

I built an NFT marketplace on Ethereum Sepolia where anyone can launch a collection, list NFTs and make offers. You can browse it without connecting a wallet.

[Explore the live demo](https://hypermarket-sepolia.vercel.app/explore) · [Source code](https://github.com/Carl0xFabCol/nft-marketplace) · [Engineering notes](https://github.com/Carl0xFabCol/nft-marketplace/blob/main/docs/ENGINEERING_NOTES.md)

- **Keeping PostgreSQL in sync with Ethereum.** My Viem indexer can replay events without creating duplicates. A [local end-to-end test](https://github.com/Carl0xFabCol/nft-marketplace/blob/main/docs/PHASE5_REHEARSAL.md) matched 203 events to 203 activity records with zero discrepancies.
- **Making Explore faster.** I cut database requests from 43 to 1 per visit. In a [local benchmark](https://github.com/Carl0xFabCol/nft-marketplace/pull/15) with 69,000 NFTs, median Largest Contentful Paint fell from 1,016 ms to 460 ms.

## Other projects

- **[StakingApp](https://github.com/Carl0xFabCol/StakingApp).** A staking contract that pays marketplace fees in ETH, shared out second by second over 7 days. It has Foundry invariant tests and a written [internal review](https://github.com/Carl0xFabCol/StakingApp/blob/main/AUDIT.md).
- **[Chainboard](https://github.com/Carl0xFabCol/Dashboard-web3).** A crypto market dashboard built on free APIs. The server caches the data, respects each API's limits and shows which sources are up or down.
- **[Entropía](https://carl0xfabcol.github.io/entropia/).** An installable web app for learning maths, logic and programming by solving problems. It works offline ([source](https://github.com/Carl0xFabCol/entropia), in Spanish).

## Tools I use

![](assets/ethereum.svg) Solidity · Foundry &nbsp; ![](assets/code.svg) Next.js · Wagmi · Viem &nbsp; ![](assets/database.svg) PostgreSQL · Supabase · Docker
