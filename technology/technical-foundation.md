# Technical Foundation

LAIR's architecture is built on a battle-tested, modular stack designed for scalability, reliability, and rapid feature development.

* **Orchestrator**: An evolved fork of ElizaOS (0.25.x) featuring advanced action routing, guardrails for safe operations, and robust tool use capabilities.
* **Data Plane**: A multi-source data aggregation layer:
  * **On-Chain Data:** Direct connection to Cronos RPC nodes for real-time transaction, wallet, and contract data.
  * **Market Data:** Integration with DexScreener and other DEX aggregators for price, volume, and liquidity information.
  * **Off-Chain Data:** A sophisticated network of crawlers for social media (X/Twitter, Telegram) and news outlets to gauge sentiment and breaking events.
* **Frontend (Streaming)**: Unreal Engine 5 paired with MetaHuman technology. This allows for high-fidelity, real-time animation of the LAIR avatar for live streams on Twitch, YouTube, and X.
* **Backend**: A Node.js/TypeScript environment with modular plugins, scraping workers, and cron jobs for scheduled tasks and continuous data polling.
* **dApp**: Built with React and WalletConnect, the dApp will serve as the primary interface for token-gated services, staking, and accessing the service marketplace.
