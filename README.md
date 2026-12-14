# MEV in fixed gas price blockchains: analysis

Data and notebooks for the paper **[MEV in fixed gas price blockchains: Terra Classic as a case of study](https://arxiv.org/abs/2303.04242)** (Carrillo and Hu, 2023), written during the Flashbots MEV research fellowship ([FRP-21](https://github.com/flashbots/mev-research/blob/main/FRPs/completed/FRP-21.md)). Talk: [FRP 21: MEV in Fixed Gas Price Blockchains](https://www.youtube.com/watch?v=QCKbSYG7fz0).

On chains with a fixed gas price, searchers cannot win priority by bidding gas. These notebooks measure how searchers competed for cyclic arbitrage on Terra Classic instead.

## Contents

| Folder | What it does |
|--------|--------------|
| [`arbitrage_analysis/`](arbitrage_analysis/arbitrage_analysis.ipynb) | Detects arbitrage transactions, identifies searchers by their contracts and sender addresses, and analyses profit, cycle path length, input tokens, and failed arbitrages. Also checks whether bots run several instances that send the same transaction. |
| [`time_analysis/`](time_analysis/analysis_time.ipynb) | Measures when transactions reach mempool listeners in different regions, compares the latency between regions, and correlates it with the geographic distance between them. |

The data is in each folder as zipped CSV and JSON files: blocks, arbitrages, and execute messages per transaction.

## Related

- [frp-mev-fixed-gas-price-dashboard](https://github.com/facuzeta/frp-mev-fixed-gas-price-dashboard): a web dashboard that tracks the same metrics on Terra Classic and Osmosis.
