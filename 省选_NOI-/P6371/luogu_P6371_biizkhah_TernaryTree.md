根号分治，若 $X\le B$ 是数位 dp 板子，复杂度 $\Theta(|S|B\log V)$；否则暴力枚举 $X$ 倍数判断，复杂度 $\Theta\left(\dfrac VB\right)$。当 $B=\sqrt{\dfrac{V}{|S|\log V}}\approx 3\times 10^4$ 时最优。总复杂度 $\Theta(\sqrt{|S|V\log V})$。代码不放了。
