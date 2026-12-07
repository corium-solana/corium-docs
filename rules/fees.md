# Fees

## On the bonding curve

Every trade on the curve, buy or sell, pays a **1% trading fee**, taken in SOL.

| Share of each trade | Goes to |
|---|---|
| **0.20%** | Meteora (its protocol fee: 20% of the fee) |
| **0.296%** | The coin's **creator** (37% of what Meteora leaves) |
| **0.252%** | The coin's **supernova bounty** escrow |
| **0.252%** | The Corium **treasury** |

Corium's share (63% of what Meteora leaves, about 0.5% of volume) is split 50/50 between the coin's bounty and the treasury **by the Corium program**, every time it's claimed. [The fee router →](/rules/fee-router)

### The launch window

To take the edge off sniper bots, the fee starts at **50%** when a coin launches and decays exponentially to **1%** over the first **60 seconds**. The split above applies to whatever the fee is at that moment.

The creator's own buy in the launch transaction always pays the normal 1%.

### Worked example

A 1 SOL buy after the launch window pays 0.01 SOL in fees: 0.002 SOL to Meteora, 0.00296 SOL to the creator, 0.00252 SOL into the coin's bounty and 0.00252 SOL to the treasury.

## After graduation

A graduated coin trades on its **Meteora DAMM v2** pool. Its liquidity is **permanently locked**, and it belongs **75% to the creator and 25% to Corium**: both earn its fees by those shares, and neither can ever withdraw it.

The pool's fee **steps down as the coin grows**, so a coin that runs gets cheaper to trade:

| Market cap | Pool fee |
|---|---|
| At graduation (about 425 SOL) | **1%** |
| 4,420 SOL | 0.89% |
| 10,000 SOL | 0.80% |
| 25,000 SOL | 0.66% |
| 50,000 SOL | 0.49% |
| 100,000 SOL and up | **0.25%** |

Market caps are in SOL. The fee moves in 75 small steps between graduation and 100,000 SOL (by how far the square root of the price has risen), and back up if the price falls.

Every pool fee is taken in SOL and split the same way, whatever its size:

| Share of the fee | At 1% | At 0.25% | Goes to |
|---|---|---|---|
| **20%** | 0.20% | 0.05% | Meteora (its protocol fee) |
| **16%** | 0.16% | 0.04% | **Stays in the pool** (20% of what Meteora leaves): deeper liquidity with every trade, so bigger trades move the price less |
| **48%** | 0.48% | 0.12% | The coin's **creator** (their locked 75%) |
| **16%** | 0.16% | 0.04% | The Corium **treasury** (its locked 25%) |

When a trade comes through a referrer, such as an aggregator, the referrer gets a fifth of Meteora's part (4% of the fee) out of Meteora's share; nobody else's changes.

Coins launched before the stepped fee came in keep a flat **1%** pool fee with no compounding and a 50/50 pool (0.20% Meteora, 0.40% creator, 0.40% treasury): a coin's pool terms are set when it launches.

Graduation itself costs nothing: there is no migration fee.

## Corium Trade

| | |
|---|---|
| Any Solana token, tokenized stocks, big coins | **0.25%** of the trade, nothing else on top from Corium |
| How it's taken | A plain SOL transfer to Corium’s treasury inside the same transaction, visible to anyone. On a buy it is part of what you spend; on a sale it comes out of the SOL you get back. |
| Route | Jupiter’s best route, or straight on its bonding curve for a coin still on one, with the venue’s own fees as quoted |
| Priority fee | Set by the speed you pick: **Fast** up to 0.001 SOL, **Turbo** up to 0.004 SOL, **Ultra** up to 0.01 SOL. It goes to the network, not Corium. |

[Corium Trade →](/guide/trading#corium-trade-any-solana-token)

## Launching

| | |
|---|---|
| Creation fee | **None** |
| Network cost | About **0.03 SOL** of Solana rent for the new accounts |
| Your buy at launch | Optional, pays the normal 1% |

## Bounties and requests

| | Corium fee |
|---|---|
| Bounty on a Corium coin | **None** (the coin’s trading already pays Corium’s curve fee) |
| Bounty on a coin from another launchpad | **5%** of the bounty, **only if it pays out** |
| Request | **None** |
| Any refund | **None** |
| Opening a pot | No fee; about 0.007 SOL of Solana rent |

A finishing buy on another launchpad’s coin goes through that launchpad’s own program, at its price and fees; Corium adds nothing to it. [The rules →](/rules/pots)

## Paid back to users

| | |
|---|---|
| Weekly pools | The community pool, 10% of Corium’s fees each week (its curve fees, locked-pool fees and Corium Trade fees); the hunters’ pool, 25%; and weekly draws worth 30% of the hunters’ pool on top. [DUST & SPARK →](/rules/dust) |
| Request sponsors | 50% of Corium’s fees on a request’s winning coin: curve fees from when the request opened until graduation, and locked-pool fees for 30 days after. [Requests →](/earn/requests) |
| Partner deals | A share of Corium’s fees from the traders a partner brings: 25% for 3 months from the day each trader joins, on the standard offer. [Partner deals →](/earn/referrals#partner-deals) |

The pools and the sponsors’ share are paid in SOL from the treasury; partner deals in SOL every Monday.

## Other costs

| | |
|---|---|
| Signing in, posting, chat, profiles | Free. Signing in with a wallet is a message, not a transaction, and posting on the Feed is never paid. |
| Buying SOL with a card | Stripe’s own fees, shown in its checkout. Corium adds nothing. |
| Claiming a bounty | The Solana transaction fee, plus about 0.001 SOL of rent for your claim record |
| Solana network fees | Every transaction pays Solana's own small fee, which goes to validators |

Corium never adds a fee on top of what's shown in the trade panel.

## Checking the numbers

Every fee above for Corium's coins is set in Corium's config on Meteora's bonding-curve program (one for every coin launched since the stepped pool fee; the first one, for older coins, is kept as it was), and in the Corium program's route for each config. They are public accounts. [Program reference →](/rules/program)
