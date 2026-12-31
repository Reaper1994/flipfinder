# flipfinder

flipfinder watches eBay UK for things priced below what they normally sell for, and messages you on Telegram when it finds one.

You give it a list of items and what each is usually worth. On every run it searches eBay, throws out bad or overpriced listings, asks an AI model called **Jev** whether the rest look genuine, and sends you the best ones. You decide whether to buy: it never bids, buys or messages sellers.

It handles two kinds of item:

- **To resell:** it estimates your profit, for example on a PS5 or Mac mini.
- **To keep:** it shows how the price compares with the usual one, for example on tyres.

It's a small Go program with no third-party packages. It uses eBay's official Browse API, so there's no scraping and no eBay login. Facebook Marketplace isn't included, because it has no API for this and its terms restrict automated access.

**Contents:** [Mind map](#mind-map) · [What happens on each run](#what-happens-on-each-run) · [Reading an alert](#reading-an-alert) · [Try it](#try-it-without-any-keys) · [Set up](#set-up) · [Watchlist](#the-watchlist) · [GitHub Actions](#run-it-on-github-actions) · [Flags](#flags) · [Code guide](#code-guide) · [Problems](#common-problems)

## Mind map

```mermaid
mindmap
  root((flipfinder))
    Finds listings
      eBay Browse API
      UK only, newest first
      Normal searches
      Misspelled searches
    Filters them
      Banned or missing words
      Price and profit limits
      Too cheap to be real
      Auctions ending soon
    Checks with Jev
      Right model?
      Genuine and complete?
      Any scam signs?
      What condition?
    Tells you
      Telegram
      Index of the run
      One message per deal
      Buy, Bid or Check first
    Remembers
      seen.json
      Each deal sent once
      Again if 5% cheaper
    You control
      watchlist.json
      API keys
      Scan hours
      Alerts per run
    Runs on
      GitHub Actions
      Your computer
      A server
```

## What happens on each run

```mermaid
flowchart TD
    A[watchlist.json] --> B[Search eBay]
    B --> C{Passes the price rules?}
    C -- No --> X[Skip]
    C -- Yes --> D{Already alerted?}
    D -- "Yes, and not 5% cheaper" --> X
    D -- No --> E{Jev says it looks right?}
    E -- No --> Y[Skip and remember]
    E -- Yes --> F[Rank by score]
    F --> G[Send the best to Telegram]
    G --> H[Save to seen.json]
```

1. **Search.** It runs each item's normal searches plus deliberate misspellings such as `playstaion 5`, which fewer buyers find. Each search returns up to 50 of the newest UK listings, leaving out "for parts".
2. **Price rules.** It drops listings with banned words (box only, iCloud locked), prices that are too high or suspiciously low, and auctions that have too many bids or more than 3 hours left. Known postage counts towards the cost.
3. **Memory.** It skips anything it has already dealt with, unless the total has dropped by 5% or more. Entries are forgotten after 21 days.
4. **Jev check.** Only the survivors are sent to Jev, which keeps the cost down. If Jev can't be reached, the listing is still sent, marked **Check first**.
5. **Rank and send.** Items to keep come first, then resale deals by score. Anything over the per-run limit waits for a later run.

### What Jev decides

| Question | Listing is dropped when |
|---|---|
| Is it the right model? | under 50% likely |
| Is it the complete, working item? | under 50% likely |
| Does it show scam, stolen or locked signs? | 60% likely or more |
| What condition is it in? (0 faulty to 3 like new) | below 1 |

Worn items and those with some risk signs are kept with a lower score. The thresholds are in `Decide` in [jev.go](jev.go).

Jev receives the listing's title, short description, price, condition, listing date and the seller's feedback figures. It doesn't get the seller's username or your Telegram details.

## Reading an alert

Each run that finds something starts with an index, then sends one message per deal:

```
🔎 flipfinder: 3 new deals

1. 🟢 Bid · PS5 console
£190 total · ~£130 profit · score 252
```

```
#1/3 · 🟢 Bid · PS5 console
Playstaion 5 console digital + 2 games
Bid       £190.00
Postage   £0.00
Total     £190.00
Resale    ~£320
Profit    ~£130 (68% ROI)
Score     252
Advice    Bid
Condition Used
Location  Uxbridge
✅ looks genuine
⏱ auction ends in 1h34m, 2 bid(s) — final price will be higher
🔤 misspelled title — fewer buyers will find it
Open on eBay
```

| Term | Meaning |
|---|---|
| 🟢 **Buy** | Fixed price, and nothing looked wrong |
| 🟢 **Bid** | An auction ending soon, and nothing looked wrong |
| 🟡 **Check first** | Something needs a look: wear, risk signs, a low-feedback seller, unknown postage, or no Jev check |
| **Resale** | Your `market_price`, minus selling fees if you set any |
| **ROI** | Profit as a share of what you'd pay |
| **Score** | Used to rank deals. It's based on profit and ROI, and has no maximum |
| **Typical**, **Limit** | Shown instead of Resale and Profit for items to keep |

**Before you buy:** alerts are leads, not guarantees. Ask for a photo of the item switched on, check that Macs aren't Activation Locked and consoles aren't banned, and always pay through eBay.

## Try it without any keys

You need [Go](https://go.dev/dl/) 1.24.7 or later. This uses made-up listings and prints to your terminal:

```bash
go run . -demo -config testdata/demo-watchlist.json
```

## Set up

| Service | Needed? | Where to get it | Variables |
|---|---|---|---|
| eBay | Yes | [developer.ebay.com](https://developer.ebay.com): create an app and use its **Production** App ID and Cert ID | `EBAY_CLIENT_ID`, `EBAY_CLIENT_SECRET` |
| Telegram | Yes, to get alerts | Message **@BotFather**, send `/newbot` and copy the token. For the chat ID, see below | `TELEGRAM_BOT_TOKEN`, `TELEGRAM_CHAT_ID` |
| Jev | Recommended | A [TypeSafe](https://console.typesafe.ai/keys) key. Without it, only the price rules run and every alert says **Check first** | `TYPESAFE_API_KEY` |

**Telegram chat ID:** send your bot any message, open `https://api.telegram.org/bot<TOKEN>/getUpdates` and copy `chat.id`.

Set the variables, then test before going live:

```bash
export EBAY_CLIENT_ID=... EBAY_CLIENT_SECRET=...
export TELEGRAM_BOT_TOKEN=... TELEGRAM_CHAT_ID=...
export TYPESAFE_API_KEY=...

go run . -ping       # test Telegram and Jev
go run . -dry -v     # real search, printed here, with the reason for each skip
go run .             # send alerts to Telegram
```

Never commit your keys.

**eBay sandbox keys** (the App ID contains `-SBX-`) also need `EBAY_ENV=sandbox`. The sandbox only has test listings, so it proves the setup works but won't find real deals.

## The watchlist

[watchlist.json](watchlist.json) holds what to look for. **Every profit figure depends on `market_price`**, so check it against eBay *sold* listings or CeX every few weeks.

```json
{
  "name": "PS5 console",
  "queries": ["ps5 console", "playstation 5 console"],
  "typo_queries": ["playstaion 5"],
  "market_price": 340,
  "max_buy_ratio": 0.75,
  "min_profit": 50,
  "min_price": 120,
  "exclude": ["controller only"]
}
```

**For each item**

| Setting | What it does |
|---|---|
| `name`, `market_price` | Required, along with at least one search. `market_price` is what the item normally sells for |
| `queries`, `typo_queries` | Normal and misspelled searches |
| `max_buy_ratio` | Highest total to consider, as a share of `market_price`. Default 0.75 |
| `min_profit` | Smallest profit worth an alert, in pounds |
| `min_price` | Anything cheaper is treated as a box, cable or part |
| `exclude` | Words that rule a listing out |
| `require_any` | The title must contain at least one of these |
| `require_all` | Groups of words. The title must contain at least one from every group |
| `new_only` | Only new items |
| `buy_under` | For items to keep: alert at or below this total. Ignores `max_buy_ratio` and `min_profit` |
| `any_price` | For items to keep: alert on every match that passes the other rules, with no upper limit |
| `pickup_radius_miles` | Only allow collection-only listings within this distance of `postcode`. Adds one search per normal query |

**For the whole file**

| Setting | What it does | Default |
|---|---|---|
| `marketplace` | eBay site | `EBAY_GB` |
| `postcode` | First half of your postcode, such as `SW1A`, for postage and collection | none |
| `auction_max_hours_left` | Ignore auctions with longer left than this | 3 |
| `auction_max_bids` | Ignore auctions with more bids than this | 3 |
| `sell_fee_pct` | Your selling fees, such as `0.13` for 13% | 0 |
| `suspicious_below` | Drop fixed-price listings under this share of `market_price` | 0.45 |
| `global_exclude` | Banned words for every item | none |

**eBay's daily limit:** eBay allows 5,000 calls a day by default. Each search uses one, and the current watchlist makes 121 searches per run, so about 40 runs a day is the most it can do. Add items or run more often with that in mind.

## Run it on GitHub Actions

The included [workflow](.github/workflows/flipfinder.yml) runs flipfinder on a schedule, so your computer can stay off.

1. Fork or push this repo to your GitHub account. On a fork, turn workflows on in the **Actions** tab first. Your watchlist, including `postcode`, is visible to anyone if the repo is public.
2. Go to **Settings → Secrets and variables → Actions** and add the variables from [Set up](#set-up) as **secrets**.
3. Go to **Actions → flipfinder → Run workflow**. **Dry run** is ticked by default, so deals only go to the run log. Public repos have public logs.

It wakes every 30 minutes and, by default, scans between 7am and midnight UK time. GitHub can start runs late. You can change these under the **Variables** tab without editing code:

| Variable | What it does | Default |
|---|---|---|
| `SCAN_HOURS` | UK hours to scan, such as `7-9,12,18-22`, or `off` to pause | `7-23` |
| `MAX_ALERTS` | Most alerts per run | 20 |
| `EBAY_ENV` | Set to `sandbox` for sandbox keys | production |

**Manual run options:** **Ping** only tests Telegram and Jev, and **reset_seen** forgets past alerts so current deals are sent again.

**Cost:** standard runners are free for public repos. In a private repo the schedule uses roughly 1,450 minutes a month, because even a wake-up that doesn't scan is billed as a minute. GitHub may also pause schedules in public repos after 60 days without activity.

**On your own server:** keep it running with `-every`. With the current watchlist, use 40 minutes or longer to stay within eBay's limit:

```bash
go run . -every 40m
```

## Flags

| Flag | Default | What it does |
|---|---|---|
| `-config` | `watchlist.json` | Which watchlist to use |
| `-state` | `seen.json` | Where past alerts are remembered |
| `-demo` | off | Use sample listings. Needs no keys and sends nothing |
| `-dry` | off | Print deals instead of sending them, and leave `seen.json` unchanged |
| `-ping` | off | Test Telegram and Jev, then exit |
| `-every` | run once | Keep running at this interval, such as `40m` |
| `-max` | 8 | Most alerts per run. The GitHub workflow uses 20 |
| `-v` | off | Log why each listing was skipped |

## Code guide

| File | What it does |
|---|---|
| [main.go](main.go) | Reads the flags and runs each step in order. Start with `RunOnce` |
| [config.go](config.go) | Loads and checks the watchlist |
| [ebay.go](ebay.go) | Signs in to eBay and searches it |
| [filter.go](filter.go) | Price rules, profit and score (`Evaluate`) |
| [jev.go](jev.go) | Asks Jev about a listing and applies the answers (`Decide`) |
| [notify.go](notify.go) | Writes and sends alerts, and manages `seen.json` |
| [conc.go](conc.go) | Runs searches and checks in parallel, 4 at a time |
| [demo.go](demo.go) | Sample listings and answers for `-demo` |

Run the tests with:

```bash
go test ./...
```

## Common problems

| What you see | What to do |
|---|---|
| No alerts | Often there's simply nothing good enough. Run `go run . -dry -v` to see why listings were skipped |
| `ebay token: 401` | Check both eBay keys. Sandbox keys also need `EBAY_ENV=sandbox` |
| `ebay search …: 429` | You've hit eBay's limit. Scan less often or remove some searches |
| `telegram: 400` or `403` | Check `TELEGRAM_CHAT_ID`, and make sure you've messaged the bot first |
| Every alert says **Check first** | `TYPESAFE_API_KEY` is missing or failing. Run `go run . -ping` |
| `unknown field` when starting | There's a misspelled setting in `watchlist.json` |
| Profits look wrong | Update `market_price` for that item |
