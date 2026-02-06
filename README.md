# **Merkle Airdrop**

This Solidity project is built on Foundry development framework, it inherits resources from "OpenZeppelin" like IERC20, SafeERC20, MerkleProof, EIP712, ECDSA and "Murky" contracts are used to work with cryptography.

## Overview

This is an implementation of ***Merkle Airdrop***. For this project, the focus will be on an ***ERC20 Airdrop***, these tokens are gifted for free to eligible recipients. Eligibility for an airdrop is usually determined by specific criteria, such as being a developer on the protocol, an active community participant, or having interacted with a particular dApp.

***Merkle proofs*** are used to efficiently verify if a given address is on the eligibility list without storing the entire list on-chain. This significantly saves gas and storage. A crucial feature is allowing anyone to call the "***claim***" function on behalf of an eligible address. This means the recipient doesn't necessarily have to pay gas for the claim transaction if a third-party submits it.

To ensure that claims are authorized by the rightful owner of the eligible address, even if submitted by a third party, the contract implements digital signature verification. It checks the **V**, **R**, and **S** components of an ***ECDSA*** signature. This prevents unauthorized claims or individuals receiving tokens they might not want.

***EIP-712*** is used to create a standardized, structured message (account + amount) that users sign off-chain.
The contract reconstructs this typed message hash using ***getMessageHash*** and verifies the signature on-chain to ensure the claim was authorized by the account, even if a third party submits the transaction.

## Functionality

**```constructor(bytes32 merkleRoot, IERC20 airdropToken)```**

- Sets up the airdrop contract: saves the approved list (Merkle root) and which token will be distributed.

**```claim(address _account, uint256 _amount, bytes32[] merkleProof, uint8 v, bytes32 r, bytes32 s)```**

- lets an account (or someone submitting for them) collect their tokens. It checks three things — the account hasn’t already claimed, the account really authorized this claim (signature), and the account+amount are in the approved list (Merkle proof). If all checks pass it marks the account as claimed, emits a claim event, and sends the tokens.

**```getMessageHash(address account, uint256 amount)```**

- Produces the exact message that the account should sign off-chain to authorize a claim for that amount. (Used to generate/verify the signature.)

**```_isValidSignature(address account, bytes32 digest, uint8 v, bytes32 r, bytes32 s)```**

- Checks whether the provided signature was actually signed by the given account. Returns true if the signature matches the account.