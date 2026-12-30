# Open Trade Calculator

A free, open-source tool designed to help small businesses and independent traders estimate the costs and profitability of international shipments.

> **Project status: Early development.** Version 0.3 is a simple landed-cost estimate. It is not a customs declaration or tax calculator.

## Current version

Version 0.3 (`index.html`) lets you enter goods value, freight to the EU border, freight after the border, insurance, other costs, duty rate, import VAT rate, quantity and selling price per unit (excl. VAT).

It calculates customs value, duty, import VAT, total cash amount, net cost, cost per unit, profit and margin. The interface is available in Bulgarian, English and Turkish. Decimal commas and points are both accepted.

The currency selector (EUR, USD, TRY) does not convert amounts.

## Run it

Open `index.html` in a modern web browser. No installation or server is required.

## Important calculation assumptions

This version uses a simplified model:
- Customs value = goods + freight and insurance to the EU border.
- Duty = customs value × duty rate.
- Import VAT base = customs value + duty + freight after the border + other costs.
- Import VAT = VAT base × VAT rate.
- Net cost and profit assume import VAT is fully recoverable.

Actual customs value, VAT base, rates, fees and tax recovery depend on the countries, goods, customs procedure, transport route and applicable law. Verify all inputs with customs/tax authorities or a qualified professional before relying on the result.

## Planned roadmap

1. Validate the calculation model with real-world examples.
2. Add separate cost categories and clearer tax-base controls.
3. Add supplier comparison.
4. Add automated tests and documentation.

## Contributing

Suggestions, bug reports and contributions are welcome. Please open a GitHub issue and describe the use case.

## License

MIT. See [LICENSE](LICENSE).
