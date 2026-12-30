# Open Trade Calculator

A free, open-source tool designed to help small businesses and independent traders estimate the costs and profitability of international shipments.

> **Project status: Early development.** Version 0.1 is a simple landed-cost estimate. It is not a customs declaration or tax calculator.

## Current version

The first MVP (`index.html`) lets you enter:
- goods value
- freight and insurance
- other costs to destination
- customs duty rate
- import VAT rate
- quantity

It calculates an indicative customs value, duty, VAT base, import VAT, total cash amount including VAT, estimated cost excluding recoverable VAT, and cost per unit.

## Run it

Open `index.html` in a modern web browser. No installation or server is required.

## Important calculation assumptions

This first version uses a simplified model:
- Indicative customs value = goods value + freight + insurance.
- Duty = indicative customs value × duty rate.
- Indicative VAT base = customs value + duty + other entered costs.
- Import VAT = indicative VAT base × VAT rate.
- Net estimated cost assumes import VAT is fully recoverable.

Actual customs value, VAT base, rates, fees and tax recovery depend on the countries, goods, customs procedure, transport route and applicable law. Verify all inputs with customs/tax authorities or a qualified professional before relying on the result.

## Planned roadmap

1. Validate the calculation model with real-world examples.
2. Add separate cost categories and clearer tax-base controls.
3. Add supplier comparison and profit/margin calculations.
4. Add Bulgarian, English and Turkish interfaces.
5. Add automated tests and documentation.

## Contributing

Suggestions, bug reports and contributions are welcome. Please open a GitHub issue and describe the use case.

## License

MIT. See [LICENSE](LICENSE).
