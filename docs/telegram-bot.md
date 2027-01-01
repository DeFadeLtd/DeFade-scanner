# The Telegram bot

[@DeFadeAnalyzerBot](https://t.me/DeFadeAnalyzerBot) runs DEFADE scans in Telegram and tells you when hands it has seen before launch again.

## Commands

| Command | What it does |
|---|---|
| `/scan <address>` | A full risk analysis of any token, on any chain DEFADE supports. Pasting an address works too |
| `/radar on` · `/radar off` | Start or stop Crew Radar alerts (Silver and Gold, below) |
| `/top <address>` | Follow a token and get a message as it nears its crew's usual top (Silver and Gold). On an EVM chain, add the chain if the bot can't find it: `/top 0x… base` |
| `/top` | The tokens you follow |
| `/untop <address>` | Stop following a token |
| `/signals` | Signals alerts: a message for each new listing (Silver and Gold) |
| `/runningnow` | The coins running now on Signals (Silver and Gold) |
| `/warming` | The coins warming on Signals, not listed yet (Silver and Gold) |
| `/trending` | Trending tokens on every chain, or on one: `/trending base` |
| `/connect` | Link your DEFADE Pro account |
| `/help` | How to use the bot |

A scan comes back as one message: a card image, then the token, its verdict, chain and address, and each section of the report under its own title. Its buttons open each module (bundles, snipers, whales, insiders and more) and the full report on defade.org.

## Free and Pro

- **Free:** 3 scans a day in the [DEFADE community](https://t.me/DeFadeChat).
- **Bronze, Silver and Gold:** scans in a private chat with the bot, and the Pro modules on every card.
- **Silver and Gold:** Crew Radar, `/top` and the Signals commands too.

To link Pro, send `/connect`, then open [defade.org/link](https://defade.org/link) while logged in and paste the 6-digit code from there as a reply.

## Crew Radar

Crew Radar sends you an alert when hands DEFADE has seen before launch a new token: a creator or its funder with rugs on record, an operator band, or a creator whose earlier launches reached a market. It listens to:

| Chain | Launchpads |
|---|---|
| **Solana** | pump.fun, bonk.fun and the other Raydium LaunchLab launchpads, Meteora's bonding curve (Jupiter Studio and others), boop.fun |
| **BSC** | four.meme, flap.sh, Clanker, Cracker.fun, Pangea, Genius and the other Pons launchpads |
| **Base** | Clanker, Zora, flap.sh, o1, Cracker.fun, Pangea |
| **Ethereum** | Clanker, Stockereum.fun, Pangea |
| **Robinhood** | the Pons launchpads, Virtuals, Flywheel, FOBO, flap.sh, Clanker, Cracker.fun, Pangea |
| **Arc** | Argus, Peach, Warp and the Pons launchpads |
| **Monad** | nad.fun, flap.sh, Cracker.fun |
| **Elysium** | Ascend, Montra, Mesa, Kleos, ElysPump, Clanker, Boxa, Forge, BunnyPad, aka.fun, CatPad |
| **Ink** | Hookit, Krakt, StonkPad, Inkdrops, InkyPump, Sentry, Sumi, Beam, Vooter, Okto, Clanker, Cumi, Tsunami, Manta, Ink Protocol, Kalos, Otomate, RokyPad, PAYDAY, Inkcoming, Wizart, Meridian, Bankr |

Each alert says why the launch was flagged and carries the crew's usual play from [Exit Playbook](modules.md#what-the-dev-did): where their earlier launches usually peaked, when, and how far they fell after. Its buttons scan the token in the bot, open it on DEFADE, copy the whole address, or stop the alerts.

The bot then follows the launch for a day and messages you once as the market cap reaches 80% of the crew's usual peak, and once as the token reaches the age their launches usually peaked at. `/top` follows any other token the same way, up to 25 at a time.

A subscriber gets at most 40 launch alerts a day, and one per crew every three hours. When the daily limit is reached the bot says so, and when alerts resume; the tokens you follow keep messaging you.

## Watchlist

Watchlist alerts (`/watch`, `/watchlist`, `/unwatch`) are paused for now. Scan any token with `/scan` in the meantime.
