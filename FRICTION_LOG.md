# Friction Log

This is a short build log documenting the friction points I encountered while building **TradeProof on 0G**.

The goal is not to complain, but to record where a first-time builder may need clearer guidance.

## 1. Local Environment Setup

The first friction point was not 0G itself, but the local development environment.

I did not have Node.js or Homebrew installed at the beginning, so I had to set up the basic local environment before running the starter kit.

**Possible improvement:**  
A short “check your environment first” section could help new builders verify Node.js, npm, Git, and wallet setup before starting.

## 2. Private Key Handling

The `.env` setup was simple, but private key handling is sensitive.

For a first-time builder, it is important to know:

- use a fresh test wallet
- never use a main wallet
- never commit `.env` to GitHub

**Possible improvement:**  
Make the test-wallet warning more visible in the quick start guide.

## 3. Download Output Path

After uploading a file, I used the root hash to download it back.

At first, I expected the downloaded file to be saved with my custom filename, but the starter kit saved it using the root hash by default.

The download worked, but the default behavior was not immediately obvious.

**Possible improvement:**  
Add one clear example showing both default download behavior and custom `--output` usage.

## 4. From Upload Demo to Real Use Case

The upload flow itself was straightforward once the environment was ready.

The harder part was understanding what kind of data actually makes sense for decentralized storage.

For this demo, I chose a structured export trade record because it represents a data snapshot that may need long-term availability, neutrality, and verifiability across different parties.

## Key Takeaway

The main value of this demo was not just uploading a JSON file.

It helped me understand that 0G Storage becomes meaningful when the data has cross-party, long-term, and verifiable value.
