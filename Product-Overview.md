## Why

We build Hermes towards fulfilling Informal's Vision of _creating a secure, sustainable and scalable Interchain serviced by the Cosmos Hub_. Our contribution is towards solving the problem that existing infrastructure is fragile and cannot support 10x growth in networks or traffic.


## What

Hermes is an IBC relayer. It is a central element of our mandate to build and operate robust node and relaying software to power the Interchain. The functionality consists of production-grade relaying software serving the full suite of [IBC protocol standards](https://github.com/cosmos/ibc#interchain-standards), among them:
- ICS07 (Tendermint light client)
- ICS20 (Fungible Token Transfer)
- ICS27 (Interchain Accounts)
- ICS28 (Cross-Chain Validation)
- ICS29 (Relayer Incentivisation Mechanism)


## How

- **Architecture:** For a high-level architectural description, see [architecture.md](https://github.com/informalsystems/hermes/blob/master/docs/architecture/architecture.md).
    - We use Architecture Decision Records (ADRs) to track major decisions on how the Hermes software is evolving. See [here](https://github.com/informalsystems/hermes/tree/master/docs/architecture#table-of-contents) all our ADRs.

- **QA:** Our testing regimen comprises 2 levels:
    1. We have integration tests covering various network binaries and with numerous test cases: https://github.com/informalsystems/hermes/tree/master/tools/test-framework
    2. We provide support to networks who test with Hermes in their CI/CD, for example [Gaia E2E tests](https://github.com/cosmos/gaia/blob/main/tests/e2e/e2e_ibc_test.go) or [Osmosis E2E tests](https://github.com/osmosis-labs/osmosis/tree/main/tests/e2e).
- **Security:** There are no established security practices specifically for Hermes. Please direct your security reports to the [IBC-go repository](https://github.com/cosmos/ibc-go/security/policy) or see the "Who" section below.
    - Note: The [disclosure log](https://github.com/informalsystems/hermes/blob/master/docs/disclosure-log.md) documents problems we have uncovered while specifying and implementing Hermes. Some of the cases recorded there might have been fixed.

## Who

Product owner: Adi Seredinschi [@adizere](https://github.com/adizere).

- If you are a Hermes user:
    - Please find a community of Hermes users on the **IBC Gang** Discord server [here](https://discord.gg/FqPe6nDS7w).
- For general inquiries with Informal
    - Please get in touch with us at <hello@informal.systems>.


## Tech debt

- Architecture issues: [`label:relayer-next`](https://github.com/informalsystems/hermes/labels/relayer-next)
- Implementation issues: [`label:bug,code-hygiene`](https://github.com/informalsystems/hermes/issues?q=is%3Aopen+is%3Aissue+label%3Abug%2Ccode-hygiene)

## Onboarding material

- **Contributor guideline:** [contributing.md](https://github.com/informalsystems/hermes/blob/master/CONTRIBUTING.md)
- If you are a external contributor seeking to develop Hermes feature or fork:
    - For feature requests or submitting a bug, we actively maintain and triage the [issues in this repository](https://github.com/informalsystems/hermes/issues), so that would be the best place.
    - The present Wiki and the [Discussions](https://github.com/informalsystems/hermes/discussions) in this repository are a place to start if you're looking for development help.
    - See also these excellent [tutorials on IBC](https://tutorials.cosmos.network/academy/3-ibc/)
- If you are an Informal employee, see [here](https://www.notion.so/informalsystems/IBC-rs-Knowledge-Base-a897298ccb454aac8e714ee058b9ed51#727aa6436bef4aa2a63c461fe249ece9)