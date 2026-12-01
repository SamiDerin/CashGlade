# Cashglade

**Learn to save, invest, and earn before it costs you anything.**

Cashglade is a financial education platform designed to help people develop real-world money skills through hands-on experience. Explore simulated markets, practice budgeting, learn about investing, play educational games, and get answers from an AI financial coach.

No real money. No financial risk. Just learning through experience.

Website: https://samiderin.github.io/CashGlade/

## Features

### Simulate

Practice trading across five asset classes in a simulated market.

- Stocks: AAPL, TSLA, MSFT, AMZN, NVDA
- Cryptocurrency: BTC, ETH, SOL, DOGE
- Commodities: Gold, Silver, Oil, Natural Gas
- Forex: EUR/USD, GBP/USD, USD/JPY, AUD/USD
- Futures: S&P 500, Crude Oil, Gold, Corn

Explore TradingView charts and track your virtual cash, holdings, portfolio value, and profit or loss.

### Games

Learn financial concepts through three interactive games.

**Budget Survivor**

Manage monthly income across rent, food, transportation, entertainment, and savings. Navigate unexpected expenses over 12 months while building financial stability.

**Lemonade Stand**

Run a small business for 10 days. Set prices, manage production, respond to weather and customer demand, and learn about revenue, costs, and profitability.

**Compound Machine**

Explore compound interest and see how regular contributions, time, and different rates of return affect long-term growth.

### AI Coach

Get help understanding financial concepts and making sense of financial situations.

- Understand financial terminology
- Explore financial scenarios
- Ask questions about investing and saving
- Learn about different financial strategies
- Receive educational explanations

The AI Coach provides general financial education, not personalized financial advice.

### Learn

Explore six foundational financial lessons.

- Why saving comes first
- The power of compound interest
- Investing fundamentals
- Understanding risk across financial markets
- Increasing income and building wealth
- Practical budgeting strategies

## Getting Started

### Visit Online

Open Cashglade directly in your browser:

https://samiderin.github.io/CashGlade/

No installation is required.

### Run Locally

Clone the repository:

```bash
git clone https://github.com/SamiDerin/CashGlade.git
cd CashGlade
```

Open index.html in your browser:

```bash
open index.html
```

On Windows:

```bash
start index.html
```

Alternatively, start a local Python server:

```bash
python -m http.server 8000
```

Then visit http://localhost:8000.

## How to Use

### Trading Simulator

1. Open the Simulate section.
2. Select an asset class.
3. Choose an asset.
4. Enter the quantity you want to buy or sell.
5. Review your portfolio and track its performance.
6. Reset your portfolio whenever you want to start again.

### Educational Games

1. Open the Games section.
2. Select a game.
3. Make decisions using the available controls.
4. Observe how your decisions affect the results.
5. Restart and experiment with different approaches.

### AI Coach

1. Open the AI Coach section.
2. Enter a financial question.
3. Submit your question.
4. Review the explanation and ask follow-up questions.

## Data and Privacy

- Portfolio information is stored locally in your browser using localStorage.
- No account creation is required.
- AI Coach messages are sent to Anthropic's API for processing.
- Review the application's API configuration and privacy practices for further details.

## Technology

- Frontend: HTML, CSS, and JavaScript
- Charts: Custom SVG charts and TradingView widgets
- AI: Anthropic API
- Hosting: GitHub Pages

## Market Simulation

The simulated market uses a drift and random walk model.

- Asset prices update every 2.2 seconds.
- Each asset has its own volatility setting.
- Prices cannot fall below zero.
- Historical price data is maintained for sparklines.
- Simulated prices are independent of actual market prices.

The simulator is designed for educational purposes and does not execute real trades.

## Learning Outcomes

Cashglade helps users develop an understanding of:

- Compound interest and long-term saving
- Risk and potential returns
- Budgeting and financial planning
- Business pricing and profitability
- Trading mechanics and portfolio management
- Financial terminology and market concepts

Cashglade is an educational platform, not a financial advisory service. No real money is involved in its simulations.

## Roadmap

- Leaderboards
- Achievements and badges
- Portfolio exports in CSV and PDF formats
- Mobile application
- Additional educational games
- Historical portfolio performance
- Multi-language support

## Contributing

Suggestions, bug reports, and feature ideas are welcome. Open a GitHub issue or submit a pull request to contribute to the project.

## License

This project is open source. Users are welcome to explore, modify, and learn from the code.

## Contact

For bug reports, feature requests, or educational collaboration, use the GitHub repository's Issues and Discussions sections.

**Cashglade**

Financial education through practice and experience.
