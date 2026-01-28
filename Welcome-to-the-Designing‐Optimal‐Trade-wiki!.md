 # Part 1: Modeling Profit as a Function of Trade Size
What You Just Built
You've learned to optimize trade size by balancing return against market impact. Here's what each piece does:

**Profit function (P(x)=αx−βx**2 −cx)**: This models the fundamental tradeoff in trading. The linear term αx captures expected gains, while the quadratic term βx**2 captures market impact that grows faster than your position. Transaction costs cx are a fixed drag per share.

**First-order condition (P′(x)=0)**: Setting the derivative to zero finds where marginal benefit equals marginal cost. The solution x∗ =(α−c)/2β gives you an exact, defensible answer to "how much should I trade?"

**Second derivative test (P′′(x)=−2β<0)**: Confirms your critical point is a maximum, not a minimum. The negative second derivative means the profit function is concave, there's a unique optimal size.

**Sensitivity analysis**: The formulas reveal how optimal size responds to changing conditions. Higher costs → trade less. Less liquid markets (higher β) → trade smaller. These aren't rules of thumb, they're mathematical consequences.

**A concrete example**: Suppose you expect $0.05 profit per share, market impact is 0.0001 per share squared, and costs are $0.01 per share. Your optimal size is 200 shares, yielding $4 profit. Trading 400 shares seems better (double the position!) but actually yields only $0 because market impact eats all your gains.

**Why this matters**: Every institutional trader faces this exact problem. The profit function you built is a simplified version of what firms like Two Sigma and Citadel use to size orders. The math scales, the same calculus works whether you're trading 200 shares or 2 million.