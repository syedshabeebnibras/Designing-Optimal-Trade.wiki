What You Just Built
You've learned to model stop-loss placement as an optimization problem. Here's what each piece does:
Expected value formulation (E(s)=p(s)⋅G−(1−p(s))⋅s): This equation captures the fundamental stop-loss tradeoff. The first term is your expected gain (win probability × gain amount). The second term is your expected loss (loss probability × stop distance). Every stop-loss decision is implicitly choosing a point on this function.

Win probability function (p(s)): The key insight is that p(s) increases with stop distance. Looser stops are less likely to trigger, so you win more often. But when you lose, you lose more. This creates the tradeoff that makes an interior optimum exist.

Boundary behavior: You analyzed what happens at the extremes. As s→0, you always get stopped out immediately, expected value approaches zero. As s→∞, you almost always win, but rare losses can be devastating. Neither extreme is optimal.

A concrete example: Suppose your profit target is $100 (G = 100). With a $10 stop, you might win 30% of the time. With a $50 stop, you might win 70% of the time. The expected values are 0.30×100−0.70×10=23 vs 0.70×100−0.30×50=55. The looser stop is better here, but there's some optimal stop in between that maximizes expected value.

Why this matters: Every trader sets stops, but most do it by intuition or fixed rules ("always use 2%"). You now understand that optimal stop placement depends on the specific probability structure of your strategy. Different strategies warrant different stops, and calculus can find them.


