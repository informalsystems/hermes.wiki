## Motivation

With the IBC ecosystem starting to see more interest and buy-in from non-Cosmos chains, the types of relaying use-cases will expand rapidly as a result. Hermes' current architecture does not allow an adequate degree of flexibility for relayer developers to easily enable such use-cases. The Relayer-Next project (you might also hear it referred to as the _relayer framework_ or the _relayer library_) aims to address this lack of flexibility; it seeks to re-architect Hermes' back end such that the different components that comprise its relaying pipeline can be composed together in a much more functional and modular fashion. 

While the hope is that such a re-architected relayer back end will lead to a more performant and maintainable Hermes codebase, such a composable back end will also be open sourced as a library for the benefit of other relayer developers. We hope that such a library will make it much easier to spin up new relayer instances that address currently-nonexistent relaying use-cases. 

## What functionality does the Relayer-Next library support?

- [x] Cosmos-Cosmos relaying
- [x] Telemetry
- [x] Message batching 
- [ ] Solomachine-Solomachine relaying
- [ ] Cosmos-Solomachine relaying

## How is the relayer framework implemented?

The relayer framework implementation is centered around three kinds of contexts:
- The [relay context][relay-context]
- The [chain context][chain-context]
- The [transaction context][tx-context]

Each context contains the environment and dependencies that are required for operations in that context to work. For instance, the chain context contains parameters for talking to full nodes, while the transaction context contains the wallet credentials necessary for signing transactions.

The relay context is special in that it contains two chain sub-contexts, the source and destination contexts, which correspond with the sending of an IBC packet from a source chain to a destination chain. Compared to the current iteration of the Hermes relayer, the role of the two chain sub-contexts is fixed, i.e., a source chain always remains a source chain. This implies that in order to perform bi-directional relaying of IBC packets between two chains, _two_ relay sub-contexts are needed in order to handle packets in each direction.

In addition to the source and destination chain contexts, the relay context also has two dynamic context parameters: the _target_ chain context, and the _counterparty_ chain context. These denote which chain context the relay context is currently targeting. For example, if the relay context were to send messages to the source chain context, then the target chain context would be the source chain. This helps to differentiate the different kinds of chains the relay context is interacting with, and helps to avoid coding errors caused by mistaking one chain with another.

[relay-context]: https://github.com/informalsystems/hermes/blob/soares/relayer-next/crates/relayer-components/src/base/relay/mod.rs
[chain-context]: https://github.com/informalsystems/hermes/blob/soares/relayer-next/crates/relayer-components/src/chain/mod.rs
[tx-context]: https://github.com/informalsystems/hermes/blob/soares/relayer-next/crates/relayer-components/src/base/transaction/mod.rs


## In Depth Articles

- [Concurrency Architecture](https://github.com/informalsystems/hermes/wiki/RelayerNext-Concurrency-Architectures)