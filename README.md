# lottery.aleo

**A private on-chain lottery on [Aleo](https://aleo.org), written in Leo.**

A weekend experiment with zero-knowledge smart contracts from December 2023, based on the official Leo lottery example.

## How it works

- `play()` issues the caller a **private `Ticket` record**: only its owner can see it
- The on-chain `finalize` step draws the outcome with Aleo's built-in randomness (`ChaCha::rand_bool`)
- At most **5 winners**, and the lottery closes at **block 1000**

The whole program is in [src/main.leo](src/main.leo).

## Run

Requires [Leo](https://developer.aleo.org/leo/):

```sh
leo run play       # run locally
leo execute play   # execute and produce a proof
```
