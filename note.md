# Methodology

The analysis was conducted using the January and February 2020 e-commerce event datasets. Both datasets were concatenated into a single dataframe and processed through a standardized cleaning pipeline including duplicate removal, timestamp conversion, missing value handling, and memory optimization using categorical and downcasted numeric data types.

The funnel framework was built around three core customer actions:
- View
- Cart
- Purchase

Users were considered converted at each stage if they completed at least one corresponding event. Funnel conversion metrics were calculated using:
- View → Cart Rate
- Cart → Purchase Rate
- Overall View → Purchase Rate

Category-level analysis focused on the top 8 most-viewed categories, measuring unique viewers, cart users, purchasers, and conversion efficiency.

Monthly comparison analysis evaluated January versus February funnel performance and calculated percentage-point conversion improvements.

Product opportunity analysis identified highly viewed products with weak purchase conversion performance to highlight optimization opportunities.

Price outlier detection was performed exclusively on purchase events using the Interquartile Range (IQR) method to calculate lower and upper thresholds and isolate abnormal transaction values.

# Growth Insights

1. The dataset contained approximately 4.3 million total events across January and February, with view events accounting for 85.1% of all interactions while purchases represented only 6.2%. This indicates strong discovery traffic but a substantial drop-off before checkout. Improving product detail pages and checkout clarity could reduce funnel leakage.

2. The overall view-to-cart conversion rate reached 10.2%, while the cart-to-purchase conversion rate was significantly higher at 71.4%. This suggests that users who add products to the cart demonstrate strong purchase intent. Increasing cart creation through personalized recommendations and urgency messaging could materially improve revenue.

3. February showed a +0.8 percentage point improvement in overall conversion performance compared to January. This positive month-over-month movement indicates that either seasonal demand or platform optimizations improved user purchase behavior. Replicating February acquisition and merchandising strategies may sustain conversion growth.

4. The accessories category achieved the strongest conversion efficiency at 12.1%, outperforming the platform average. This suggests that lower-price or impulse-oriented categories generate faster purchase decisions. Expanding promotional visibility and bundled offers for accessories may further increase total order volume.

5. The top 5 brands generated approximately 34% of all purchases, revealing strong concentration around a limited group of brands. Additionally, the average purchase value was approximately $26.8, while the maximum observed transaction exceeded $2140. This indicates both a stable mid-range purchasing segment and the presence of premium high-value customers. Strategic loyalty campaigns for top-performing brands and premium customer retention programs could improve long-term revenue growth.
