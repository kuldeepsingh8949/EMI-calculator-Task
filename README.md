# EMI Calculator

A simple, responsive loan EMI calculator built with plain HTML, CSS, and JavaScript.

## Features

- Enter a loan amount, annual interest rate, and tenure.
- Adjust values with synchronized sliders.
- See the estimated monthly EMI, total interest, and total repayment in Indian rupees.
- View a principal and interest breakdown.
- Use the page on desktop or mobile.

## Run locally

Open `index.html` in a web browser. No dependencies or build step are required.

To serve it locally from the project folder, run:

```sh
python3 -m http.server 8000
```

Then visit <http://localhost:8000>.

## Calculation

The calculator uses the standard reducing-balance EMI formula, with the annual interest rate converted to a monthly rate:

```text
EMI = P × r × (1 + r)^n / ((1 + r)^n − 1)
```

Where `P` is the principal, `r` is the monthly interest rate, and `n` is the number of monthly payments. At 0% interest, EMI is calculated as `P / n`.

The displayed result is an estimate. Actual lender payments may vary due to fees, rate changes, and loan terms.
