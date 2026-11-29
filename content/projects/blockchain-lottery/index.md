---
title: "Blockchain Lottery"
type: "projects"
status: live
project_type: "Prototype"
tags:
  - "blockchain"
prominence: 2
featured_image: "/images/projects/blockchain-lottery.png"
banner_image: "/images/projects/banners/blockchain-lottery.jpg"

overview: "As an in-house R&D project, we built a demo cryptocurrency lottery in Unity, connected to wallets such as Metamask through Moralis and run by a Solidity smart contract on the Polygon Mumbai testnet, to learn the fundamentals of Web3 without spending real cryptocurrency."

technologies: ["Blockchain", "Unity", "Cryptocurrency", "Solidity", "Moralis", "Polygon", "Metamask"]

key_facts:
  - label: "Who it's for"
    value: "Our team, learning Web3 for future client work"
  - label: "Our role"
    value: "In-house R&D: Unity app, wallet integration, smart contract"
  - label: "Network"
    value: "Polygon Mumbai testnet, targeting Ethereum"
  - label: "Entry fee"
    value: "0.01 ether (test currency)"

overview_image:
  src: "/images/projects/blockchain_lottery-1024x638.png"
---

<div class="gallery gallery-2col">

![Unity C# method that calls the lottery's placeBet smart contract function through Moralis, setting the value, gas and gas price.](/images/projects/moralis_code.png "Placing a bet from Unity through Moralis")

![Solidity smart contract code with a placeBet function costing 0.01 ether and a distribute function that sends the whole pot to the winner.](/images/projects/sol-1.png "Sample of code from the smart contract")

</div>

<!-- writeup -->

## The brief

We wanted to understand blockchains and cryptocurrency well enough to build with them. Rather than read about Web3, we made a small working app that covers its fundamentals: connecting a crypto wallet such as Metamask to an application, and running a smart contract on a blockchain such as Ethereum.

A lottery is a good test, because the people taking part normally have to trust whoever runs it.

## What we built

- **A lottery app in Unity.** Players connect their wallet and pay to enter. A C# method in Unity calls the contract's `placeBet` function through Moralis, setting the value, gas and gas price.
- **Moralis** as the blockchain node provider, with its APIs and services for building Web3 apps.
- **A smart contract in Solidity** that takes an entry fee of 0.01 ether from each player. When the round closes, the lottery's owner selects the winner from everyone who entered, and the contract's `distribute` function sends the whole pot to the winner's wallet.
- **A test network.** The app runs on the Polygon Mumbai testnet, which works like the live blockchain but uses test currency, so no real cryptocurrency is spent on entries or gas fees.

## Why a smart contract

A smart contract is code that lives on a blockchain and acts as the middleman in an agreement between people. Once deployed it can't be changed, and anyone can read it, so players can see exactly what it will do before they take part.

Every entry and payout is also recorded on the blockchain. Anyone can check who entered, how much was in the pot and where the winnings went.

## Technology

| Part | Technology |
|---|---|
| App | Unity, C# |
| Blockchain access | Moralis (node provider and APIs) |
| Wallet | Metamask |
| Smart contract | Solidity |
| Network | Polygon Mumbai testnet; Ethereum as the target |

## Questions

**Did the lottery use real money?**
No. It ran on the Polygon Mumbai testnet with test currency.

**Who picks the winner?**
The lottery's owner selects the winner when the round closes; the smart contract then pays the whole pot to that player, and the payout is recorded on the blockchain.

**Can Unusual Technologies build Web3 or blockchain apps?**
Yes. This prototype covers wallet integration and smart contracts, the building blocks of most Web3 apps. See also [PopUp View](/projects/popup-view/), an app whose campaigns include NFT art.
