# Part 2: Optimal Leverage and Risk Penalty

What You Just Built
You've learned to find optimal leverage using risk-adjusted returns. Here's what each piece does:
Risk-penalized return (R(ℓ)=ℓμ− 0.5 * ℓ2 * σ2): This function captures why "more leverage = more money" is dangerously wrong. The linear term ℓμ is your amplified expected return. The quadratic term 1/2 * ℓ2 * σ2 is the risk penalty that grows with the square of leverage.

Kelly Criterion (ℓ∗ = μ / σ2): This elegant formula gives optimal leverage as expected return divided by variance. It's the same Kelly Criterion used by legendary investors like Ed Thorp. High Sharpe ratio strategies warrant more leverage; volatile strategies warrant less.

Quadratic penalty growth: You discovered that doubling leverage quadruples the risk penalty. This asymmetry is why overleveraged traders blow up, the math punishes them disproportionately.

Volatility sensitivity: When volatility increases from 20% to 30% with the same 8% expected return, optimal leverage drops from 2x to 0.89x. The formula explains why professional traders reduce positions during volatile periods, it's not fear, it's math.

A concrete example: With 8% expected return and 20% volatility, optimal leverage is 2x. You should borrow to double your position. But if volatility spikes to 40%, optimal leverage drops to 0.5x, you should actually hold less than your capital allows. The formula adapts automatically.

Why this matters: The Kelly Criterion is used by hedge funds, prop traders, and sports bettors worldwide. Understanding why 
ℓ∗ = μ / σ2 works, not just memorizing it, lets you apply the logic to any risk-return tradeoff. This is the mathematical foundation of position sizing.