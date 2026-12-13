# EMI Calculator

A responsive, single-page loan EMI calculator built with plain HTML, CSS, and JavaScript. Enter a loan amount, annual interest rate, and tenure to estimate the monthly payment and total borrowing cost.

## Features

- Editable loan amount, interest rate, and tenure fields
- Synchronized sliders for quick adjustments
- Monthly EMI, total interest, and total repayment estimates
- Principal and interest breakdown
- Indian rupee formatting and responsive layout
- No frameworks, dependencies, or build step

## Run locally

Open `index.html` in a web browser, or serve the project folder with Python:

```sh
python3 -m http.server 8000
```

Then visit <http://localhost:8000>.

## EMI formula

The calculator uses the monthly reducing-balance formula:

```text
EMI = P × r × (1 + r)^n / ((1 + r)^n − 1)
```

`P` is the principal, `r` is the monthly interest rate (annual rate divided by 12), and `n` is the number of monthly payments. At 0% interest, the EMI is `P / n`.

## Publish with GitHub Pages

**Live demo:** [EMI Calculator](https://kuldeepsingh8949.github.io/EMI-calculator-Task/)

The page is published with GitHub Pages from the `main` branch. Its source is in the [EMI-calculator-Task GitHub repository](https://github.com/kuldeepsingh8949/EMI-calculator-Task).

## Note

Results are estimates using monthly reducing-balance interest. A lender's actual payment can vary with fees, rate changes, and loan terms.
