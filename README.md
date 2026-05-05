# TradeProof on 0G
TradeProof is a minimal dapp that stores a structured export trade record on 0G Storage.

The demo uses NTC thermistor export trade data as a real-world scenario, showing how decentralized storage can be used for verifiable business data snapshots.

## Why I Built This
I come from a traditional manufacturing and export trade background. I wanted to connect AI infra with a real business data scenario.

This demo explores one question:
> What kind of business data actually makes sense for decentralized storage?

## Why 0G?
Not every business record should be stored on decentralized storage.
- Databases are good for daily operations.
- Cloud storage is good for internal collaboration.
- Full on-chain storage is too expensive for larger files.
- 0G Storage is useful when a data snapshot needs long-term availability, neutrality, and verifiability.

In this demo, a trade record is uploaded to 0G Storage and can be retrieved by its root hash.

## Demo Scenario
The uploaded JSON file represents a structured export trade record, including:
- Product category
- Model information
- Client country
- Quantity
- Sample / quotation status
- Metadata

Scenario: NTC thermistor export trade.

## 0G Storage Proof
- Network: 0G Galileo Testnet
- Storage mode: Turbo
- Data type: structured trade record JSON
- Root Hash: `your root hash`
- Tx Hash: `your tx hash`
- Explorer: your explorer link

## Tech Stack
- 0G Storage
- TypeScript
- Vite
- Node.js
- MetaMask
- 0G Galileo Testnet

## How to Run Locally
```bash
npm install
cp .env.example .env

Edit .env:

NETWORK=testnet
STORAGE_MODE=turbo
PRIVATE_KEY=your_test_wallet_private_key

Upload a file:

npm run upload -- ./data/sample-trade-data.json

Download by root hash:

npm run download -- 0xYOUR_ROOT_HASH

Run the frontend:

cd web
npm install
npm run dev

Open:
http://localhost:5173/
```

## Next Steps
- Add browser upload
- Add wallet connection
- Support encrypted trade records
- Add AI-agent-readable metadata
- Build a clearer workflow for cross-party trade record verification

## Builder Notes

I documented the friction points I encountered while building this demo in [FRICTION_LOG.md](./FRICTION_LOG.md).

## Credits
This project is built on top of the 0G Storage TypeScript Starter Kit.
