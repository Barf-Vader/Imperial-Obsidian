Money now is worth more than money later. 
- Compounding moves cash forward in time, by multiplying
- Discounting moves cash backwards, by dividing

# Compounding
- One year: W1 = W(1 + r), where r is rate. If we have varying rates, then we multiply W by (1 + ri) for all rates each year.
- ![[Screenshot 2026-12-04 at 22.11.42.png]]
- Seven ten rule - money at 7% doubles in about 10 years, and at 10% in about 7 years.

### Compounding more than once a year
- Rates are quoted per year (nominal rate r), but interest is often added m times a year. each time you get r/m. Since interest is added more often, it starts earning interest sooner and you end up with more than r over the year.
- **Effective rate** is the once-a-year rate that gives the same growth.
- ![[Screenshot 2026-12-04 at 22.19.47.png]]
- Note - a loan you don't repay grows by exactly the same formulas.

## Present value: moving money back in time
Discounting runs compounding in reverse. Asks how much you need today to end up with A later. its A multiplied by discount factor d, d < 1.
![[Screenshot 2026-12-04 at 22.28.24.png]]

## Cash flow stream
`x₀, x₁, …, xₙ` is a list of payments, with `xₖ` arriving at the end of period k. We can move every payment to the end - future value FV, or back to today PV. We discount or compound because money isnt worth same in diff times!!![[Screenshot 2026-12-04 at 22.33.57.png]]

##### Why compare investments using PV?
Ideal bank charges the same rate for saving and borrowing, has no fees and treats every amount the same. Two streams are equivalent if such a bank can turn one into the other by lending or saving. 

#### Two streams are equal if and only if their PVs are equal

### NPV Net present value
The PV of all cash flows, with costs counted as negative. 
NPV above 0 means the investment beats leaving money in the bank.

# Spot rates: the term structure
- there isn't one interest rate, Lending for 1 years, 5 years, or 10 years pay a different rate. Spot rate st is the annual rate for money lent from today until time t.
- Plotting st against t gives the **spot rate curve**.
- usually slopes upwards, lender want a higher rate to tie money up for longer.
- **inverted** when it slopes down. That happens when short-term rates jump and investors expect them to fall back.

Each spot rate gives a growth factor and a discount factor, depending on the compunding convention.![[Screenshot 2026-12-04 at 22.56.33.png]]

## Bonds
A bond is a loan you can buy. you pay price today, the borrower pays you a fixed amount of interest each year, call the coupon, and repay the face value at the end.

# Forward rates
- forward rate `f_(i,j)` is interest rate agreed today for lending from a future time i to j.
- Can work it out from spot rates with comparison principle.
- Locking it for two years same as 1 year now time 1 year fixed rate today.![[Screenshot 2026-12-04 at 23.17.13.png]]![[Screenshot 2026-12-04 at 23.19.49.png]]
- Implied forward rates, rates actually quoted in market can differ because of market imperfections.

### expectation dynamics
- Expectation dynamics reads forward rates as the market's forecast of next year's spot rates. 
- Forward rates also give discount factors between two future dates.
- Discounting from k back to i in one step equals discounting k->k and then j->i.

# Running present value
- we can value a stream backwards, one period at a time.
- Usually we calc PV in one go, but we can calculate same answer by walking back one year at a time.