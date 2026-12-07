# Privacy

<p class="lede">Two separate switches. The <b>private balance</b> in your Cori wallet hides how much you hold and send. A <b>private account</b> hides who you are on Corium. Neither makes your trades private: every trade is a Solana transaction anyone can look up.</p>

| | Hides | Doesn't hide |
|---|---|---|
| **Private balance** | How much SOL and how many tokens sit in it, and how much you send privately | That you moved funds in or out, or that a private send happened between two addresses |
| **Private account** | Your name, profile, posts and follows from everyone but you | Your wallets' trades and transfers, which stay on the public chain like any wallet's |

## The private balance

The Cori wallet can keep part of what it holds in a **private balance**, built on Helius's Solana Privacy Rings. What's in it is shielded: only your wallet can see how much it holds or sends. When it's on for your wallet, an **Assets | Private** switch sits at the top of the [wallet](/guide/wallet#the-wallet).

<figure class="pic phone"><img src="/shots/ui-private-balance.webp" alt="A private balance of 1.25 SOL that only its owner can see, and a private send as the chain shows it: amount hidden" /><figcaption>Only you see what it holds. The chain shows a private send happened, not how much. Example figures.</figcaption></figure>

| | |
|---|---|
| **Move in** | SOL or a token from your public balance into the private one. Moving in shows on the chain like any transfer; what you do with it after stays private. |
| **Move out** | Back to your public balance, on the same wallet. That shows on the chain too. |
| **Send** | SOL from your private balance to another wallet's private balance, by its address or **@handle**. They need a private balance turned on. Anyone can see that a private send happened between the two addresses, never how much. |

- **The first time**, your wallet publishes its private address so it can be paid privately. That costs about **0.0012 SOL** in rent, once.
- **The network fee** (about **0.00001 SOL**) comes from your public balance.
- **It opens with your wallet.** On a new device, **Unlock** it with your passkey to see it.
- **Activity** in Private mode lists your moves in and out and your private payments. Only your wallet can read them.
- **Your passkey** is asked for the first move in, for a move in or out over your instant trade limit, and for **every private send**. A move within your limit signs at once, like a small trade.

::: warning What it is not
The private balance is for holding and sending. There's no private trading: a trade always comes from your public balance, in the open. And it hides amounts, not people: who sent to whom can still be seen on chain.
:::

The private balance is in the Cori wallet only, on the web and in [version 2.3.0 of the apps](/guide/apps). A wallet app like Phantom doesn't have it.

## A private account

**Settings → Private account** is your account's own switch, saved the moment you flip it. While it's on:

<figure class="pic phone"><img src="/shots/ui-private-account.webp" alt="The Private account switch in Settings, and what everyone else sees: This account is private" /><figcaption>One switch in Settings, and everyone else sees a private account.</figcaption></figure>

- **Nobody can find you** by your X handle, your Discord or your @handle, or in search.
- **Nobody sees your profile** or your [Portfolio](/guide/portfolio): they're told the account is private.
- **Your name is gone** from boards and the Feed. You stay on the weekly boards and are still paid; the board shows your wallet's address instead of your name.
- **What you said is hidden** from others, and your follows are quiet: the people you follow aren't told it's you.
- **You can't post**, reply, comment or call while it's on.

Turn it off and everything is as it was: nothing is deleted.

A private account still trades, earns and is paid. Its wallets' trades stay on the public chain like any wallet's: anyone who knows an address can look it up.

**Next:** [The apps →](/guide/apps)
