# Storm Money · storm-money-web

The game client for **Storm Money: Chain Edition**. It is a static page that gives the player a testnet key, signs real transactions against the [storm-economy contract](https://github.com/Storm-Money/storm-economy-contract), and shows the leaderboard from the [backend](https://github.com/Storm-Money/storm-money-backend).

**Contents:** [What Storm Money is](#what-storm-money-is) · [How the repositories fit together](#how-the-repositories-fit-together) · [User workflow](#user-workflow) · [Roadmap](#roadmap) · [Run locally](#run-locally) · [How it works](#how-it-works) · [Configuration](#configuration) · [Deploy](#deploy) · [Limitations](#limitations) · [Project layout](#project-layout) · [Contributing](#contributing) · [Licence](#licence)

## What Storm Money is

Storm Money is a 20-round personal-finance game about one idea: **buy things that pay you, until what they pay covers what you spend.** You start with 10 cash and a salary of 8 per round. Expenses start at 5 and rise every 3 rounds. Each round you get two actions: buy a **stall** (+1 income per round), buy a **business** (+4 per round), or do a **side hustle** (+3 cash now). A die roll at the start of each round can bring a market dip, an emergency bill or a storm that destroys an uninsured asset. You become **Free** when your passive income covers your expenses. Your final score is passive income minus expenses at round 20. Running out of cash means bankruptcy.

**Chain Edition** runs the whole economy as a smart contract on the Stellar testnet. Every move is a real signed transaction, so anyone can replay any game from the public event log. The audience is crypto-curious players. They learn the money lesson and, along the way, what an on-chain app is: keys, signatures, fees, public state, and why on-chain randomness is hard.

| | |
|---|---|
| **Network** | Stellar **testnet** only. Test tokens, no real money. |
| **Live contract** | `CBO4POPU3FQXXYE353LKO6KNHT2QJRZGOFDTQEKELS3H2ZZBNEPF3SOE` ([Stellar Expert](https://stellar.expert/explorer/testnet/contract/CBO4POPU3FQXXYE353LKO6KNHT2QJRZGOFDTQEKELS3H2ZZBNEPF3SOE)) |
| **Leaderboard API** | https://backend-production-fb315.up.railway.app ([`/stats`](https://backend-production-fb315.up.railway.app/stats)) |
| **Play it** | Not hosted publicly yet. Run the web client locally ([storm-money-web#17](https://github.com/Storm-Money/storm-money-web/issues/17)) |
| **Success metric** | **Completion rate**: games finished ÷ games joined. On 2026-12-06 it was 1 finished out of 8 started. |

## How the repositories fit together

| Repository | What it is | Runs on |
|---|---|---|
| [storm-economy-contract](https://github.com/Storm-Money/storm-economy-contract) | The game rules and every player's state, as a Soroban smart contract written in Rust. **The source of truth.** | Stellar testnet |
| [storm-money-web](https://github.com/Storm-Money/storm-money-web) | The game client: a static page that creates a player key, signs transactions and calls the contract directly. | Any static host (none yet) |
| [storm-money-backend](https://github.com/Storm-Money/storm-money-backend) | An indexer plus a read-only API. It copies contract events into Postgres and serves the leaderboard and stats. | Railway (Node + Postgres) |

```mermaid
flowchart LR
  subgraph browser["Browser"]
    W["storm-money-web<br/>(index.html · app.js)"]
  end
  subgraph chain["Stellar testnet"]
    C["storm-economy contract<br/>(game state + rules)"]
    R["Stellar RPC"]
  end
  subgraph railway["Railway"]
    B["storm-money-backend<br/>(indexer + API)"]
    D[("Postgres")]
  end
  W -- "signed txs: join, roll_and_pay, take_action, …" --> R --> C
  W -- "get_state (read)" --> R
  C -. "contract events" .-> R
  B -- "getEvents, every 10 s" --> R
  B --> D
  W -- "GET /leaderboard, /stats" --> B
```

Three rules keep this simple:

1. **The contract is the only source of truth.** The backend is a cache of public events. If it is down or behind, gameplay still works; only the leaderboard goes stale.
2. **The web client talks to the chain directly.** There is no game server and no custody. The player's browser holds a disposable testnet key and signs its own transactions.
3. **The contract ID is the link between the repos.** It appears in three places, and they must match: `CONTRACT_ID` at the top of the web client's `app.js`, the backend's `CONTRACT_ID` environment variable, and the deployments table in the contract README. The contract has no upgrade function, so any rule change produces a new contract ID. That means updating all three, in the order set out in [storm-economy-contract#14](https://github.com/Storm-Money/storm-economy-contract/issues/14).

## User workflow

| # | The player… | What happens underneath |
|---|---|---|
| 1 | Opens the page | The web client loads the Stellar SDK and reads the leaderboard from the backend. |
| 2 | Clicks **Create your identity** | Generates an Ed25519 keypair in the browser. It is stored in `localStorage` and shown on screen on purpose. |
| 3 | Clicks **Get funded** | Friendbot sends test XLM to that address to pay transaction fees. |
| 4 | Picks a persona and name, then joins | Signed `join(player, persona)`. The persona changes real numbers on-chain; the name and avatar stay in the browser. |
| 5 | Plays a round | Signed `roll_and_pay` (die, payday, bankruptcy check), then up to two `take_action` calls. Loans, repayment and insurance are optional free actions. |
| 6 | Repeats to round 20 | The last action publishes `GameFinished` with the score. A bankrupt game ends early with score −999. |
| 7 | Checks the leaderboard | The backend has indexed the events and ranks finished games by score. |

**The known problem in this flow** is step 5: a full game takes 61 or more signed transactions, and most players stop partway. Cutting a round to a single transaction is the top roadmap item.

## Roadmap

The cross-repo tracking issue is [storm-economy-contract#14](https://github.com/Storm-Money/storm-economy-contract/issues/14). If this section and that issue disagree, the issue is right.

**Now: in review**
- CI on all three repos: contract [#12](https://github.com/Storm-Money/storm-economy-contract/pull/12), backend [#62](https://github.com/Storm-Money/storm-money-backend/pull/62), web [#13](https://github.com/Storm-Money/storm-money-web/pull/13).
- Contract **v3** ([contract#13](https://github.com/Storm-Money/storm-economy-contract/pull/13)). It adds `play_round`, which plays a whole round in one transaction, `get_config`, which reports the rule numbers, and events for joins, loans and insurance. It is already deployed on testnet at `CDRJL2JJEFNL6DZSA5HROPVSOIMLUI2374ZZSY7LATLG5YM7DBH4BUJ5`, but nothing uses it yet.
- Backend decodes v3 events ([backend#63](https://github.com/Storm-Money/storm-money-backend/pull/63)) and fixes the Railway TLS crash-loop ([backend#64](https://github.com/Storm-Money/storm-money-backend/pull/64)).
- Web: round planner ([web#14](https://github.com/Storm-Money/storm-money-web/pull/14)) and an in-game layout that keeps the next round above the fold ([web#15](https://github.com/Storm-Money/storm-money-web/pull/15)).

**Next: switch to v3 and get it in front of players**
1. Redeploy the backend from `main`. The live API is behind ([backend#65](https://github.com/Storm-Money/storm-money-backend/issues/65)).
2. Decide what happens to leaderboard history when the contract ID changes ([backend#67](https://github.com/Storm-Money/storm-money-backend/issues/67)).
3. Point the backend, then the web client, at v3. Each round becomes one signed transaction ([web#16](https://github.com/Storm-Money/storm-money-web/issues/16)).
4. Host the web client at a public URL and record it here ([web#17](https://github.com/Storm-Money/storm-money-web/issues/17)).

**After that**
- Read the rule numbers from `get_config` instead of hardcoding them in the client ([web#18](https://github.com/Storm-Money/storm-money-web/issues/18)).
- Add a browser smoke test in CI ([web#19](https://github.com/Storm-Money/storm-money-web/issues/19)).
- Stop `play_round` from failing a whole round over one unaffordable action ([contract#15](https://github.com/Storm-Money/storm-economy-contract/issues/15)).
- Turn database TLS verification back on outside Railway's private network ([backend#66](https://github.com/Storm-Money/storm-money-backend/issues/66)).

**Open decisions**
- Should the contract get an upgrade path, so a rule change stops leaving players behind on old contracts ([contract#16](https://github.com/Storm-Money/storm-economy-contract/issues/16))?

**How we judge progress:** completion rate. If one-transaction rounds and a public URL don't raise it clearly above 1 in 8, the problem is the game, not the plumbing.

## Run locally

There is no build step and nothing to install.

```bash
python3 -m http.server 8743      # from the repository root
# open http://localhost:8743
```

Open it as a real page in a browser. Sandboxed previews, such as Claude Artifacts, block the cross-origin calls to Stellar RPC and Friendbot.

## How it works

- `index.html` holds the markup, `style.css` the visual design, and `app.js` all the behaviour as one ES module.
- `@stellar/stellar-sdk` 17.4.0 is loaded from jsDelivr. The contract is called through the SDK's `contract.Client`, which simulates each transaction, signs it with the player's key and submits it.
- Every action writes a line to the transaction log, with a link to the transaction on Stellar Expert.
- Milestones (achievements) unlock only from confirmed on-chain results, never from client-side guesses.
- The leaderboard panel is optional. If the backend is unreachable, gameplay is unaffected.

| Stored in `localStorage` | Key |
|---|---|
| Player's testnet secret key | `stormMoneyChainSecret` |
| Display name and avatar | `stormMoneyChainOperator:<address>` |
| Unlocked milestones | `stormMoneyChainAchv:<address>` |
| Sound on or off | `stormMoneyChainMuted` |

## Configuration

These constants are at the top of `app.js`:

| Constant | Value | Must match |
|---|---|---|
| `CONTRACT_ID` | `CBO4POPU…3SOE` (v2) | The backend's `CONTRACT_ID` and the contract's deployments table |
| `RPC_URL` | `https://soroban-testnet.stellar.org` | The contract's network |
| `FRIENDBOT_URL` | `https://friendbot.stellar.org` | The network (testnet only) |
| `LEADERBOARD_API` | `https://backend-production-fb315.up.railway.app` | Where the backend is deployed |

## Deploy

Any static host works: GitHub Pages, Netlify, Cloudflare Pages or S3. Serve the repository root as is. **It isn't hosted anywhere public yet.** When it is, record the URL here and in the repository's About field ([#17](https://github.com/Storm-Money/storm-money-web/issues/17)).

## Limitations

- **The key lives in `localStorage`, unencrypted.** That is acceptable only because it is a disposable testnet key with no value. Never point this client at mainnet without replacing this with a real wallet.
- **Many signatures per game.** On v2 a full game is 61 or more signed transactions. Moving to v3's `play_round` makes it one per round ([#16](https://github.com/Storm-Money/storm-money-web/issues/16)).
- **The rule numbers are hardcoded** for the action previews and can drift from the contract ([#18](https://github.com/Storm-Money/storm-money-web/issues/18)).
- **No automated browser tests yet** ([#19](https://github.com/Storm-Money/storm-money-web/issues/19)).

## Project layout

```
index.html       page structure
style.css        visual design (terminal / ledger look, responsive)
app.js           identity, Friendbot, contract calls, round planner, milestones, sound, leaderboard
docs/HISTORY.md  design passes and live verification log
```

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). In short: branch from `main`. Check every change in a real browser against testnet: generate, fund, join, play one round. For layout changes, check at 390 px and 1280 px. The design history is in [docs/HISTORY.md](docs/HISTORY.md).

## Licence

[Apache-2.0](LICENSE), the same as the other two Storm Money repositories.
