![Carlos Fabregat Collado — Full-stack Web3 developer · Solidity / TypeScript / Ethereum](assets/banner.jpg)

I've used DeFi protocols since 2021. Now I build Ethereum apps, from the contracts that settle trades to the interfaces people use to sign them.

Based in Spain · Open to Web3 roles · [Portfolio](https://carl0xfabcol.github.io/micuarto/) · [LinkedIn](https://www.linkedin.com/in/carlosfabregat/)

## Hypermarket

[![Hypermarket on Sepolia — Explore NFTs and launch collections](assets/market.jpg)](https://hypermarket-sepolia.vercel.app/)

I built an NFT marketplace on Ethereum Sepolia where anyone can launch a collection, list NFTs and make offers. You can browse it without connecting a wallet.

[Explore the live demo](https://hypermarket-sepolia.vercel.app/explore) · [Source code](https://github.com/Carl0xFabCol/nft-marketplace) · [Engineering notes](https://github.com/Carl0xFabCol/nft-marketplace/blob/main/docs/ENGINEERING_NOTES.md)

- **Keeping PostgreSQL in sync with Ethereum.** My Viem indexer can replay events without creating duplicates. A [local end-to-end test](https://github.com/Carl0xFabCol/nft-marketplace/blob/main/docs/PHASE5_REHEARSAL.md) matched 203 events to 203 activity records with zero discrepancies.
- **Making Explore faster.** I cut database requests from 43 to 1 per visit. In a [local benchmark](https://github.com/Carl0xFabCol/nft-marketplace/pull/15) with 69,000 NFTs, median Largest Contentful Paint fell from 1,016 ms to 460 ms.

## Tools I use

![](assets/ethereum.svg) Solidity · Foundry &nbsp; ![](assets/code.svg) Next.js · Wagmi · Viem &nbsp; ![](assets/database.svg) PostgreSQL · Supabase · Docker
