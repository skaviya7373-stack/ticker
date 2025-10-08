real-time-stock-ticker/  index.html # Main HTML file containing structure, style, and JS
🛠️ How It Works
The stock ticker simulates data for 10 major tech companies (AAPL, TSLA, MSFT, GOOG, AMZN, NFLX, NVDA, META, IBM, ORCL).
Every 2 seconds, random stock price and percentage change values are generated, and the HTML tables update dynamically.
Key logic:
•	JavaScript setInterval() updates the data every 2000ms.
•	getRandomStockData() simulates stock price & percentage change.
•	Tables are re-rendered dynamically using DOM manipulation.
📸 Preview
Positive	Negative	Neutral
🟢 +1.23%	🔴 -0.87%	🟡 0.00%

The table updates automatically without refreshing the page: Symbol Change Last Time AAPL +1.23% 154.23 10:25:42 TSLA -0.87% 872.12 10:25:42 MSFT 0.00% 312.00 10:25:42
