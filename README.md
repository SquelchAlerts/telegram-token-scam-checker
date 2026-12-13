# Squelch Check: free Telegram token scam checker

Send a token's contract address to the bot in Telegram and get the red flags back in one message. Free, no signup, no wallet connection.

**Open it:** [@SquelchCheckBot](https://t.me/SquelchCheckBot?start=github) · **Web page:** [squelchalerts.com/check](https://squelchalerts.com/check?ref=github)

## What it checks
- Honeypot and sell-tax warnings (Ethereum, Base, BNB Chain)
- Mint powers (all chains) and freeze powers (Solana)
- Liquidity
- Holder concentration
- Signs of a bundled launch (pump.fun coins on Solana only)

## Supported chains
Ethereum, Base, BNB Chain, Solana

## How to use it
1. Open [@SquelchCheckBot](https://t.me/SquelchCheckBot?start=github) and paste the contract address. In a group, type `/check` and the address, for example `/check 0x1234...abcd`.
2. Or use it inside any chat: type `@SquelchCheckBot PEPE` and pick the token. Scammers reuse popular tickers, so check the liquidity and address in each row. Picking a token posts the result for everyone in that chat.

## Where the data comes from
GoPlus Security, DexScreener, RugCheck (backup for Solana tokens) and the Solana blockchain.

## What it can't do
A result with no red flags does not mean a token is safe. Data can be missing, especially for brand-new tokens, and a check only covers the moment you run it. Teams can still sell, and contracts can hide things that scanners miss. Squelch Check never asks for a seed phrase, a private key or a wallet connection. Anyone who does is not us.

## Also from Squelch (separate, paid)
Squelch Check is free. [@SquelchAlertsBot](https://t.me/SquelchAlertsBot?start=github) sends crypto alerts in Telegram: whale transfers, Hyperliquid liquidations, funding extremes and sudden price moves. 24 hours free, then $19 per 30 days ($15 until December 31, 2026).

Made by Squelch. Not financial advice. This repository holds documentation only, not the bot's source code.
