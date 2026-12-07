# Wallets

<p class="lede">Trade with the wallet built into Corium, or with any Solana wallet you already use, or both. Either way the keys are yours: Corium never holds them, and nothing moves without your say.</p>

## Cori's wallet

The Cori wallet is built into Corium: no extension to install, no app to switch to. It's first in **Connect a wallet**.

<ol class="steps">
  <li><b>Make one in a tap.</b> The keys are made on your device and locked with your passkey: Face ID, Touch ID, your fingerprint or Windows Hello.</li>
  <li><b>Write down your recovery phrase.</b> Twelve words, shown once. Type three of them back to prove you have them. Until you do, saving it is the first thing in your wallet.</li>
  <li><b>Fill it.</b> <b>Deposit</b> shows your address and a QR code: send SOL from another wallet or an exchange (on the <b>Solana</b> network). Or <b>Buy SOL with a card</b>.</li>
</ol>

Already have a phrase? **I have a recovery phrase** brings that wallet in: 12 or 24 words from Cori, Phantom, Solflare, Backpack or any Solana wallet, typed into Cori's own box.

Made a Cori wallet before? **Sign in first** and it comes back, so you don't make a second, empty one by mistake.

### Who holds what

| | |
|---|---|
| **Your keys** | Made and kept on your device, in a separate, locked-down part of Corium (`wallet.corium.so`) that the rest of the site can't read. Corium's servers never see them, your passkey's secret or your phrase. |
| **The backup** | When you're signed in, your wallet is also backed up to your Corium account, **sealed with your passkey**. Sign in on another device and your passkey brings the wallet there. Corium can't open the backup. |
| **Your recovery phrase** | The only sure way back if you lose this browser or phone and your passkey. Keep it on paper, private. Nobody at Corium will ever ask for it. |

In the [Android and iOS apps](/guide/apps), the Cori wallet works the same way, and its keys never leave your phone.

### Several Cori wallets

**New Cori wallet** (in the wallet's name menu, or on its **Wallets** tab) makes another one beside the first: its own keys, its own passkey and its own recovery phrase. Name it first, like *Cori on my phone* or *Savings*; the passkey carries the name too, so your device's passkey list tells them apart.

### Buying SOL with a card

**Buy SOL with a card** in **Deposit** (or **Add SOL** for another wallet) takes a card, Apple Pay or Google Pay. Stripe sells the SOL, checks who's buying, and sends it straight into the wallet you're buying for, and nowhere else. Stripe sells to people in the **US and the EU**; anywhere else, the button says so before you start.

### Instant limits

Small trades sign the moment you press **Buy**, with nothing to approve. By default:

| | |
|---|---|
| Per trade | Up to **1 SOL** |
| Per day | Up to **5 SOL** |

The limits count the SOL you put into trades, not network fees or account rent. Change them in **Limits & safety** (up to 10 SOL a trade and 50 SOL a day). Lowering them is instant; raising them asks for your passkey.

Small **sends** of SOL to a saved address or a Corium account can go without your passkey too: up to **0.05 SOL** a send and **0.25 SOL** a day by default (up to 1 SOL a send and 5 SOL a day). A send to an address you haven't saved always asks.

Anything over your limits, and any other message or transaction, asks for your passkey first and shows what it does. Before anything is signed, Cori reads what it does and checks it on Solana; a transaction that could drain the wallet is refused.

### Two taps

Because the Cori wallet signs inside Corium, with no wallet app in between to ask you, a buy button takes **two taps**: the first arms it (a check, or "Tap again to confirm" on a big one), and a second within **3 seconds** goes. On the Trade table, the first tap also gets the trade ready, so the second sends it at once. With any other wallet, which asks for itself, one tap is enough.

### The wallet

**Wallet** in the top bar (it shows your SOL; in the **You** menu on a phone) opens it:

- **The balance**, in dollars or SOL (tap to flip), **Deposit**, **Send** and your **Holdings**.
- **Activity**: what the wallet sent, received and traded, with names for the other side.
- **Saved**: your saved addresses.
- **Limits & safety**: your instant limits, your backup and recovery phrase, **Open without Face ID on this device** (trades and small sends sign at once; new addresses always ask), and **Remove the wallet from this device**.
- **Wallets**: every wallet on your account. [Your wallets →](#your-wallets-names-and-switching)

With the private balance on, an **Assets | Private** switch sits at the top. [Private balance →](/guide/privacy)

### Sending

**Send** takes an **@handle**, a **.sol** name, a saved address or any address, and any token the wallet holds. **Max** leaves nothing behind, or just the network fee. **Review** shows what goes where before you sign. An address that looks like one you've used before, but isn't, is stopped in red; so is a program, a token's own address or a token account.

### Saved addresses

Save the addresses you send to (an exchange, your Ledger) with a name. Sends to them show the name, and small SOL sends go without your passkey. A newly saved address waits **a day** before it can be sent to.

**Only send to saved addresses** locks the wallet to that list. Turning the lock off waits a day too: time to notice if it wasn't you. Your saved addresses are sealed with the wallet's key; Corium keeps a copy for your other devices, and can't read it.

## Your own wallet

Any Solana wallet that supports the Wallet Standard works: **Phantom**, **Solflare**, **Backpack** and the rest. In the Android app, your wallet app connects through Mobile Wallet Adapter (Seed Vault on a Seeker, Phantom, Solflare). Every trade opens in your wallet for you to check and approve.

Its sheet in Corium shows its holdings and activity, **Add SOL** and **Copy address**. To send, or to see its recovery phrase, open the wallet app itself. **Disconnect here** stops Corium using it in this browser; it stays on your account.

## Your wallets: names and switching

Trade from as many wallets as you like on one account: Cori wallets, wallet apps, a Ledger. Your profile and your [Portfolio](/guide/portfolio) count them all.

- **Name them.** Tap **Rename** on the **Wallets** tab, up to 32 characters. Names are yours alone: nobody else sees them.
- **Switch in one tap.** The wallet's name at the top of the wallet opens a list of every wallet: where it lives, its SOL and the one in use. Pick one, or tap **Use here** on the **Wallets** tab. **Switching never signs you out.**
- **Add more.** **New Cori wallet**, or **Connect another wallet** and sign once to add it to your account. [Linked wallets →](/guide/account#linked-wallets)
- **Rewards go here** marks the wallet your profile shows and your rewards and payouts go to. **Send rewards here** moves it to another wallet.
- **Remove from account** takes a wallet off your account. The wallet and everything in it stay as they are.

## The quick sheet and the You menu

On a phone, Corium's bar along the bottom is **Home · Trade · ⚡ · Rewards · You**.

<figure class="pic phone"><img src="/shots/quick.webp" alt="The quick sheet on a phone" /><figcaption>The ⚡ sheet on a phone: search, jump anywhere, and quick actions. Signed in, your positions sit on top.</figcaption></figure>


**⚡** opens search and quick actions in one sheet:

- **Your positions first:** what your connected wallet holds, with each one's value and how it's doing against what you paid, and **Sell**, which opens the coin's trade panel on Sell. Nothing is sent without your wallet.
- **Type** to find pages, Corium's coins, any Solana token, people and posts; your own coins that match come first. **Paste** an address: a Corium coin opens at once, anything else is searched.
- **Ask** a question ("how do bounties work?") and Cori, Corium's AI, answers.
- **Quick actions:** Post, Launch, Bounty, Trade, Invite.

On a computer the same search is the field in the top bar, or <kbd>/</kbd> or <kbd>Ctrl/Cmd</kbd>+<kbd>K</kbd> anywhere.

**You** wears your picture and opens everything else: your profile, messages, your wallet, search, every part of Corium, [Settings](/guide/account#settings), and Corium's channels on Telegram and X.

::: warning Keep your phrase safe
Corium will never ask for your recovery phrase or private key, in a post, a DM or anywhere else. Anyone who does is a scammer. [Safety →](/rules/safety)
:::

**Next:** [Privacy →](/guide/privacy)
