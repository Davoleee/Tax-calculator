# 🧮 2009 Federal Income Tax Calculator [A COS 201 Project]

![Python](https://img.shields.io/badge/Python-3.x-blue)
![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg)

A Python program to compute U.S. federal personal income tax for the year **2009**, based on IRS tax brackets.  
Supports multiple filing statuses and progressive tax calculation.

---

## 📂 Filing Status
| Code | Status |
|------|---------------------------------------------|
| 0    | Single |
| 1    | Married Filing Jointly / Qualifying Widow(er) |
| 2    | Married Filing Separately |
| 3    | Head of Household |

---

## 🚀 Usage
Clone the repository and run the script:

```bash
git clone https://github.com/Davoleee/tax-calculator.git
cd tax-calculator
python tax-calculator.py
```

The program asks for a filing status (0-3) and your taxable income, then prints the calculated tax.

### Example
```
=== 2009 Federal Income Tax Calculator ===
0 - Single
1 - Married Filing Jointly or Qualifying Widow(er)
2 - Married Filing Separately
3 - Head of Household
Enter filing status (0-3): 0
Enter taxable income: 50000

Filing Status: Single
Taxable Income: $50,000.00
Calculated Tax: $8,687.50
```

---

## 🧠 How it works
Tax is progressive: each slice of income is taxed at the rate of its bracket, and the results are added together. For a single filer with $50,000 of taxable income:

- $8,350 at 10% = $835.00
- $25,600 at 15% = $3,840.00 (the part from $8,350 to $33,950)
- $16,050 at 25% = $4,012.50 (the part from $33,950 to $50,000)
- Total: **$8,687.50**

The bracket tables live in `TAX_BRACKETS` at the top of `tax-calculator.py`, so you can swap in another tax year's numbers.

---

## 📄 License
GPL v3. See [LICENSE](LICENSE).
