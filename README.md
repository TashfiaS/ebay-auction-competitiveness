# eBay Auction Competitiveness

Predicting whether an eBay auction will be competitive, and turning the results into seller recommendations.

## Business context

Competitive auctions draw more bidding, which affects what sellers earn and the fees the marketplace collects. Sellers choose their auction settings before bidding starts, so knowing which of those choices go with competition helps them set up listings with a better chance of attracting bidders.

## Approach
- Classification tree using all predictors, then a second one using only information known before the auction
- Decision rules, tree diagram and split-line scatter plot
- Comparison with a tuned k-nearest neighbours model

## Results
| Test metric | Decision tree | k-NN |
|---|---|---|
| Accuracy | 69.6% | 68.7% |
| Precision | 76.5% | 71.4% |
| Recall | 63.2% | 70.3% |
| F1 | 0.692 | 0.708 |

Opening price is the tree's first split.

## Run it

The data is not included. Put `ebayAuctions.xlsx` next to the notebook, then:

```bash
pip install jupyter pandas numpy scikit-learn matplotlib seaborn dmba openpyxl
jupyter notebook ebay-auction-competitiveness.ipynb
```
